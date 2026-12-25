# Contributing to wasilah-mcp

Thank you for taking the time. This is a small project, so the process is short.

## Questions, bugs and ideas

Open an issue: https://github.com/mumullickm/wasilah-mcp/issues

For a bug, say what you asked the server, what it answered, and what you expected. A city name or coordinates and a date make prayer time reports easy to check.

Do not report security problems in a public issue. See [SECURITY.md](SECURITY.md).

## Sending a change

1. Fork the repository and make a branch from `main`.
2. Make the change. Keep it focused: one fix or one feature per pull request.
3. Run the tests and make sure they pass:

   ```bash
   npm install
   npm test
   ```

4. Open a pull request against `main` and describe what changed and why.

The same tests run automatically on every push and pull request.

## What a change needs to be accepted

- The tests pass. A new tool or a change in a calculation comes with a test in `test.mjs` or `test-parity.mjs`.
- Prayer times, Qibla and Hijri results stay in step with the Wasilah app. The parity tests guard this.
- No new runtime dependencies. The server is plain JavaScript modules that run on Cloudflare Workers and make no outside calls.
- Code follows the style of the file it touches: ES modules, two-space indent, single quotes.
- Religious content (dhikr, names, rulings) names its source in the pull request. Rulings are left to scholars and are not decided in code.
- Bundled data keeps its licence and attribution. See `NOTICE`.

## Licence

The project is under the MIT License. By sending a pull request you agree that your contribution is released under the same licence.
