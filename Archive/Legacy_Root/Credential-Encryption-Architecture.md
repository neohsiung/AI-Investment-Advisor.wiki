# Credential Encryption Architecture

## Overview
To ensure production stability and eliminate `401 Unauthorized` errors during forensic restoration, the system implements a **Unified Credential Resolution** strategy. This architecture allows the platform to handle API keys and sensitive tokens from multiple legacy sources without requiring complex database migrations.

## Encryption Layers

### 1. Unified Cipher (`LLMCredentialCipher`)
Located at `src/services/llm_credential_cipher.py`, this class is the central authority for decryption. It supports three distinct formats:

| Prefix | Source | Key Used | Description |
| :--- | :--- | :--- | :--- |
| `FERN:` | `llm_providers` | `LLM_CREDENTIAL_KEY` | Primary provider-level encryption. |
| `ENC:` | `settings` table | `APP_SECRET_KEY` | User-specific settings encryption. |
| `B64H:` | Legacy / Env | Base64 Hybrid | Low-entropy fallback for simple portability. |

### 2. Resolution Chain (`LLMConfigChain`)
Located at `src/infrastructure/llm/llm_config_chain.py`, this component prioritizes credential sources:
1. **Settings Override**: Checks the `settings` table for a user-specific key (e.g., `openai_api_key`). If an `ENC:` prefixed value is found, it is decrypted using the Unified Cipher.
2. **Provider Default**: If no override exists, it uses the key stored in the `llm_providers` table (decrypted via `FERN:` or `B64H:`).

### 3. Out-of-Band Adapters (e.g., Telegram)
For services that bypass the standard LLM chain (like `TelegramAdapter`), the `_clean_db_value` pattern is used to:
1. Strip potential JSON quotes added by database drivers (`asyncpg`).
2. Detect `ENC:` prefixes and route them through `LLMCredentialCipher`.

## Security Best Practices
- **Master Key Separation**: `LLM_CREDENTIAL_KEY` (Global) is distinct from `APP_SECRET_KEY` (App-level) to provide defense-in-depth.
- **Fail-Safe Resolution**: If a key is found in settings but cannot be decrypted (e.g., missing prefix), the system logs a debug message and falls back to the provider-level key instead of crashing.
- **No Plaintext Storage**: All API keys MUST be stored with one of the supported prefixes.

## Troubleshooting
If you encounter `401 Unauthorized` in logs:
1. Verify `APP_SECRET_KEY` matches the key used during the last `SettingsRepository.set()` call.
2. Check if the value in the `settings` table starts with `ENC:`.
3. Use the verification script:
   ```bash
   docker exec -it advisor_prod_worker_1 python -c "from src.services.llm_credential_cipher import LLMCredentialCipher; print(LLMCredentialCipher().decrypt('ENC:your_token_here'))"
   ```
