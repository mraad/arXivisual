# About this fork

This is a fork of [rajshah6/arXivisual](https://github.com/rajshah6/arXivisual), based on upstream commit [`ef017b3`](https://github.com/rajshah6/arXivisual/commit/ef017b3934042127eab9b1743df59c93f5399967).
Everything in the repo belongs to the original author. This fork only adds the 13 commits below.

The commits are on branch [`fix/audit-1-12`](https://github.com/mraad/arXivisual/tree/fix/audit-1-12). Each commit does one thing, so you can cherry-pick any of them alone.
The branch does not contain this file or the README note, so a pull request from it contains only the fixes.

Compare with upstream: <https://github.com/rajshah6/arXivisual/compare/main...mraad:arXivisual:fix/audit-1-12>

## Changes

| # | Commit | Change | Proof |
|---|--------|--------|-------|
| – | `f3deb08` | Azure clients send the key in the `api-key` header as well as Bearer. Some API gateways in front of Azure OpenAI accept only `api-key`. | new test |
| 12 | `0d3b5f7` | `/` redirects to `/api/health` instead of returning 404. | test suite |
| 5 | `12a054c` | `GET /api/video` runs its blocking R2 lookup in `asyncio.to_thread`, so it does not stall the event loop. | test suite |
| 7 | `f8ac83f` | The duplicate-job check and the gallery use `STALE_JOB_HOURS`, the same age the reaper uses. Before, a slow job that was still running could be started a second time. | new test |
| 11 | `a5509d7` | Temporal progress counts only successful renders, not failed ones. | test suite |
| 10 | `00c2c39` | `backend/CLAUDE.md` and the `throttle.py` docstring now match the code: the Temporal start fails closed, and the limits are counted in the DB. | docs |
| 4 | `38bacb0` | The local API binds to `127.0.0.1` by default (README, CONTRIBUTING, `docker-compose.yml`, `.env.example`, `main.py`). | config |
| 9 | `49239ce` | Removed dead files: the tracked SQLite `-shm`/`-wal` files, the unused `queries.list_papers` and `create_section`, five duplicate videos in `backend/zed_AIAYN/`, and three manual root `test_*.py` scripts. | test suite |
| 6 | `6a8a601` | The paper page refetches only while a video is `pending` or `rendering`. Before, it refetched forever for a failed video. | tsc, lint, build |
| 3 | `bbea5de` | A paper row with no stored text counts as stale and is ingested again. | new tests |
| 2 | `b643328` | A repair re-render is saved as `{viz_id}_r1`. Before, it overwrote the same R2 key, and the one-year cache header kept serving the old video. | new test |
| 8 | `919f945` | The legacy (non-Temporal) path creates new visualization ids for each run and hides the old rows only after the run succeeds. Before, a failed re-run destroyed working videos. | new tests |
| 1 | `f3cfdc6` | New opt-in `RENDER_SUBPROCESS_USER`. When the server runs as root (the container), the manim and dry-run subprocesses run LLM-generated code as that user, so they cannot read the server's secrets from `/proc`. Off by default. | unit tests |

The numbers come from a code audit of the whole repo.
Final check: backend `pytest` 480 passed, 7 skipped. `ruff`, `tsc`, `eslint` and `next build` pass.

## Open points

- Item 1 has unit tests only. Before you enable `RENDER_SUBPROCESS_USER=nobody`, test it with one render in the production image.
- With item 1 on, the render subprocess still gets the TTS key, because narration needs it.
- Items 2, 5 and 11 were not tested against real R2, a CDN or a Temporal server.
