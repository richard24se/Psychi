# OAuth2 Deep Dive 🔐

> OAuth2 flows, OpenID Connect, y implementación.

---

## Flows

| Flow | Uso | Client Type |
|------|-----|------------|
| **Authorization Code** | Web apps | Confidential |
| **Auth Code + PKCE** | SPA, mobile | Public |
| **Client Credentials** | Service-to-service | Confidential |
| **Device Code** | Smart TV, CLI | Public |

---

## Authorization Code + PKCE

```
1. App genera code_verifier + code_challenge
2. Redirect → /authorize?response_type=code&code_challenge=...
3. User logs in, consents
4. Redirect back → /callback?code=abc123
5. App → POST /token { code, code_verifier }
6. Server validates, returns access_token + refresh_token
```

---

## Python (authlib)

```python
from authlib.integrations.flask_client import OAuth

oauth = OAuth(app)
oauth.register('google',
    client_id=os.environ['GOOGLE_CLIENT_ID'],
    client_secret=os.environ['GOOGLE_CLIENT_SECRET'],
    server_metadata_url='https://accounts.google.com/.well-known/openid-configuration',
    client_kwargs={'scope': 'openid email profile'},
)

@app.route('/login/google')
def google_login():
    return oauth.google.authorize_redirect(url_for('google_callback', _external=True))

@app.route('/callback')
def google_callback():
    token = oauth.google.authorize_access_token()
    userinfo = token['userinfo']
    # Create/update user
```

---

## Conceptos Relacionados

- [[JWT Best Practices]] - JWT
- [[Flask Authentication]] - Flask Auth
- [[OWASP Top 10 Security]] - Security

---

*"OAuth2: delegate authorization, don't share credentials."*
