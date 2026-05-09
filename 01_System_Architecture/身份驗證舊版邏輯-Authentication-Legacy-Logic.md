# Authentication Legacy Logic (Extracted from src/auth.py)

This document preserves the core authentication patterns and secret resolution logic from the legacy `AuthManager` before its removal in v9.0.0.

## 1. Google OAuth Configuration
The system used `GoogleAuth` utility with the following parameters:
- **Cookie Name**: `investment_advisor_auth`
- **Redirect URI**: Defaulted to `http://localhost:8501` (configurable via `REDIRECT_URI` env var).

## 2. Robust Secret Resolution
One of the key features was the "Fall-forward" resolution of Google Client Secrets, handling common containerization and environment issues:

### Resolution Priority:
1. **Environment JSON**: `GOOGLE_CLIENT_SECRET_JSON` (Full JSON content as string).
2. **Standard File Path**: `GOOGLE_CLIENT_SECRET_PATH` or `client_secret.json` env var.
3. **Common Locations Search**:
   - `secrets/client_secret.json`
   - `client_secret.json` (root)
   - Nested search if the provided path was a directory.

## 3. Session State Management (Streamlit)
The legacy system relied on `st.session_state` for immediate UI reactivity:
- **`connected`**: Boolean flag for auth status.
- **`user_info`**: Dict containing `email`, `name`, and `picture`.
- **Status Check**: Returned `AUTHENTICATED`, `UNAUTHENTICATED`, or `LOADING`.

## 4. Path Traversal & IsADirectoryError Protection
Added in v4.1.8 to prevent crashes in environments where secrets were mounted as directories (common in Kubernetes/Docker):
```python
if os.path.exists(p) and not os.path.isdir(p):
    self.secret_path = p
```
This logic ensured that the system would not attempt to open a directory as a file.
