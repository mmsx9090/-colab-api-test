# Colab API read-only test

This repository contains a **read-only connectivity check** for the Google Colab API.

It does not create, start, stop, or delete a Colab runtime, and it does not request a GPU.

## What it checks

The GitHub Actions workflow calls the Colab `runtimes.list` and `runtimespecs.list`
REST endpoints using a Google OAuth access token obtained from a refresh token.

## Required GitHub Actions secrets

Add these in **Settings → Secrets and variables → Actions → New repository secret**:

- `GOOGLE_OAUTH_CLIENT_ID`
- `GOOGLE_OAUTH_CLIENT_SECRET`
- `GOOGLE_OAUTH_REFRESH_TOKEN`

Do not put credentials in this repository or paste them into chat.

The OAuth refresh token must belong to the Google account that you intend to use
for Colab and must be authorized with this scope:

`https://www.googleapis.com/auth/colaboratory`

The OAuth client must be configured as a Desktop app or another appropriate
installed/user OAuth client. Complete the consent flow locally; GitHub Actions
will only use the stored refresh token.

## Run

Open **Actions → Colab API read-only check → Run workflow**.

The workflow prints only HTTP status codes and a short success/failure message.
It does not print access tokens, refresh tokens, client secrets, or response bodies.

## Important

- This test does not guarantee that a GPU runtime is available.
- Do not enable Google Cloud billing for this test.
- If Google requires billing, a paid plan, or additional account verification,
  stop and review that requirement before proceeding.
