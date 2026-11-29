# noor-oauth

Stateless static OAuth2 PKCE callback relay for local NoorServer instances.

## How it works

1. NoorServer sends `https://netleader.github.io/noor-oauth/` as `redirect_uri` and encodes its local LAN origin plus a single-use random token in `state` (`noor1.<base64url>`). The PKCE `code_verifier` never leaves NoorServer.
2. After sign-in, this page validates that the target host is a local or private network address (`localhost`, `127.0.0.1`, `[::1]`, RFC 1918, `169.254.0.0/16`, `100.64.0.0/10`, ULA IPv6, `.local`, `.lan`, `.home.arpa`) and forwards the browser to `<origin>/oauth/<service>/callback`.
3. No backend, cookies, analytics, or secrets are stored here.
