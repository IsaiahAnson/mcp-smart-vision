# MCP Smart Vision

An HTTP/REST server by Mentalize that gives an AI agent eyes and hands on a Windows PC: files, data tools, shell
commands, screenshots, mouse, keyboard and windows. It is a remote-control tool, so every change is a security
change. `README.md` has the tool list, config and security behaviour; `architecture.md` has the Smart Vision
(UI Automation) design. The four Smart Vision tools are listed but not yet connected; calling one returns 500.

## Parts

- `http_server.py`: FastAPI app. API key check, IP allowlist, rate limit, tool dispatch, logging.
- `start_server.py`: launcher (`--local`, `--tunnel`, `--setup-ngrok`). Writes a `config.json` with a random key
  on first run.
- `tunnel_manager.py`: ngrok tunnel through pyngrok.
- `tools/`: one module per category. `tools/__init__.py` builds `ALL_TOOLS`.
- `tests/test_auth.py`: auth, rate limit and allowlist tests with a stub `tools` module, so they run on any OS.
- `test_gui.py`: manual smoke test of the GUI tools (Windows only).

## Commands

- Install: `pip install -r requirements.txt` (or `install.bat`)
- Run, local only: `python start_server.py --local`
- Tests: `pip install fastapi httpx pytest`, then `pytest tests`

## Rules for every change

1. **Every route but `/health` checks the key.** New routes call `verify_api_key`. The key is compared with
   `secrets.compare_digest`.
2. **No real key, no access.** A missing key, the placeholder `replace-with-your-generated-key`, or a key under
   24 characters makes every authenticated request return 503. Never add a default or fallback key.
3. **Loopback by default.** The default host is `127.0.0.1`, and tunnel mode binds to `127.0.0.1` because ngrok
   forwards to localhost. Never default to `0.0.0.0`.
4. **The allowlist and rate limit apply to every request.** Don't skip the middleware for a route, and don't
   widen when a forwarded-address header is trusted. A caller must not be able to pick its own address.
5. **Secrets stay out of git and logs.** `config.json`, `.env` files and `*.log` stay ignored. Tool calls log the
   parameter names only, never their values (they can hold file contents or typed text). Never log the API key
   or the ngrok token.
6. **The safety brakes stay.** Keep the PyAutoGUI failsafe (mouse to a corner aborts) and the pause between
   automated actions.
7. **The tool list is honest.** README counts and the "not working yet" note must match what `ALL_TOOLS` can
   actually run. A tool listed by the API but not connected says so.

## Working rules

- One topic per branch and pull request. No new dependency without a reason in the PR.
- A change to auth, the allowlist, the rate limit or config loading comes with a failing-first test in `tests/`.

## Reviewing a pull request

- Check the change against the seven rules first, then look for bugs.
- Say which rule a finding breaks and name the file and line.
- Flag a behaviour change in `http_server.py` or `start_server.py` that has no test, and a test that was
  loosened to pass.
- Treat any new tool that runs commands, writes files or sends input as security-relevant: check what it can
  reach and how its parameters are validated.
- Skip style and naming, and problems that were there before the pull request.
