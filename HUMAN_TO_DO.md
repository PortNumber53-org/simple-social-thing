# Human To Do — Simple-Social-Thing

Master checklist: [HUMAN_TO_DO.md](../HUMAN_TO_DO.md)

Updated: 2026-12-22

## Pending

- [ ] Add the production Google OAuth callback URL in Google Cloud Console.
  - Google Cloud project: `31426025739`
  - OAuth 2.0 Client ID: `31426025739-tpss7l8rkqboub24i6fq4sf0bka81poa.apps.googleusercontent.com`
  - Open: https://console.cloud.google.com/apis/credentials?project=31426025739
  - Add this Authorized redirect URI: `https://api-simple.truvis.co/auth/google/callback`
  - Remove the old `simple14.dev` callback URI if it is no longer used.
  - Why: Google login on https://simple.truvis.co stops with `Error 400: redirect_uri_mismatch` for this callback URL.
  - Done when: clicking "Sign in with Google" on https://simple.truvis.co reaches Google sign-in and returns to the site without this error.
