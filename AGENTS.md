# Agent notes

## Running and debugging
- `make run` -> `uv run humble-steam-redeem --ownership-threshold 85` (entry point `src/__main__.py:main`).
- `main()` redirects stderr to `error.log`; unexpected errors also print a one-line message on the console. Read `error.log` for the traceback.
- Tests: `make test` (`smoke_test.py`, `test_filter_logic.py`; `tests/` needs pytest, which isn't a declared dependency).
- Key-sheet merging for new exports: see `SHEET_SYNC.md`.

## Humble's 2026 site (src/humble_browser.py)
- The old `/api/v1`, `/login` and `/processlogin` are gone (Nov 2026). Humble is a Next.js site with server actions and no REST API, so keys come from driving a headless browser (`agent-browser` CLI). Upstream issue castanley/humble-steam-redeem#18 has no fix.
- Headless needs `--args "--no-sandbox,--disable-blink-features=AutomationControlled"`, a non-Headless `AGENT_BROWSER_USER_AGENT`, and `AGENT_BROWSER_PROFILE=~/.humble-browser-profile` (profile and `--state` can't be combined). With the default HeadlessChrome user agent, Humble returns a JSON 403 "Request blocked". Always probe by hand with the project's UA and args, or you'll misdiagnose.
- Login (auth.humblebundle.com, an Ory Kratos flow): the email field is `input[name=identifier]` (type=text). The profile keeps the first factor, so opening the library often lands straight on the "Second factor authentication" chooser; `_login` skips email/password in that case. The chooser buttons are "Send code to <email>" and "Use your Authenticator App (TOTP)" (longer than 80 chars, so `_click_text` takes `maxlen`). The flow expires within seconds: the user must type the 6-digit code at the prompt in their own terminal.
- Credentials live in repo-root `humble-login.env` (`USERNAME=`/`PASSWORD=`). The password has shell-special characters: parse it, never `source` it.
- `/home/library` pages tiles via the `filterUserLibrary` server action; reveal is `redeemEntitlementAction` and is irreversible. Only `reveal_key` may click Reveal.

## Git
- Commit with the GitHub no-reply address; the account blocks pushes that expose a private email.
