# Contributing

Open an issue before a large change. Keep changes within the native TUI and its package-owned Host providers; do not duplicate or replace the Harness Agent loop.

Requirements:

- Node.js `^24.22.3 || >=26.13.1`
- pnpm `11.7.0`
- official DeepSeek Harness package APIs at `0.3.0-rc.4`

Run `pnpm run verify` before submitting a pull request. Changes affecting packed installation must also pass `pnpm run verify:clean-room`.
