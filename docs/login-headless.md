# Logging in on a headless box

The bot's machine has no browser you can use, so each CLI prints a link and you open it on your phone. Install both CLIs first, following their official docs.

## Claude Code (OAuth link, code comes back)

1. The bot starts the Claude Code login on its machine.
2. The CLI prints an OAuth URL. The bot relays it to you through the Orchestrator.
3. Open it on your phone, sign in and approve.
4. The page shows a code. Paste it back into the chat.
5. The bot hands the code to the waiting CLI and confirms the login with a small test prompt.

## OpenCode (device code, nothing comes back)

1. The bot starts the OpenCode login on its machine and picks the provider.
2. The CLI prints a URL and a short code.
3. Open the URL on your phone, sign in and enter the short code.
4. Nothing to paste back. The CLI notices the approval on its own.
5. The bot confirms the login with a small test prompt.

## Care

- Login links and codes are short-lived and sensitive. Share them only in your private chat with the Orchestrator.
- Never put them in commits, PRs, files or other bots' messages.
- Approve only a login that you just asked for.
- If a link or code expires, start the login again.
- Keep the waiting CLI process alive until the login finishes.
