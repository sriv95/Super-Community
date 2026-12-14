# KC Fastfood — Super Community

261361 Software Engineering, semester 2/2569, Computer Engineering, Chiang Mai University.

**Vision:** สำหรับร้านค้าในชุมชนที่อยากมีตัวตนออนไลน์แต่ทำเว็บไซต์เองไม่ได้ แพลตฟอร์มท่องเที่ยวชุมชนนี้คือแพลตฟอร์มที่รวมหลายชุมชน ที่ให้แต่ละชุมชนแสดงร้านค้าและสินค้า และรับลงทะเบียน Workshop ได้ในที่เดียว

## Links

| What | Where |
|---|---|
| Product Backlog / task board | [GitHub Projects](https://github.com/users/sriv95/projects/7/views/1) |
| Team documents | [Notion](https://app.notion.com/p/261316-SE-KC-Fastfood-43073d9b9f5280f5a377da9cd14fb20f) |
| PRD | [docs/prd.md](docs/prd.md) |
| Staging | TBD |

## Team

| GitHub | Scrum role | Main area |
|---|---|---|
| [@sriv95](https://github.com/sriv95) | Product Owner | Project management, BA, backend |
| [@Jeanjerna](https://github.com/Jeanjerna) | Scrum Master | DevOps |
| [@ThanakornSriboonsong](https://github.com/ThanakornSriboonsong) | Developer | DevOps, QA |
| [@fUuiyaa](https://github.com/fUuiyaa) | Developer | QA, backend |
| [@huggyeiei](https://github.com/huggyeiei) | Developer | QA, backend |
| [@Kongkai670610723](https://github.com/Kongkai670610723) | Developer | UX/UI, frontend |
| [@Fuuun1024](https://github.com/Fuuun1024) | Developer | UX/UI, frontend |

## How we work (GitHub flow)

1. Pick an issue from the board.
2. Create a short-lived branch from `main`.
3. Open a pull request. No direct pushes to `main`.
4. At least one teammate reviews and approves; CI must pass once it is set up.
5. Merge.

Every member links their commit email to their GitHub account. Pair work is credited with a `Co-authored-by:` line.

Project documents are written in Markdown under `docs/` and change through pull requests like code. Meeting notes (with attendees) go to `docs/meetings/` within 2 days.

## Run locally

TBD (tech stack not chosen yet)

## CI and deployment

[![CI](https://github.com/sriv95/KC-Fastfood---Super-Community/actions/workflows/ci.yml/badge.svg)](https://github.com/sriv95/KC-Fastfood---Super-Community/actions/workflows/ci.yml)

CI scans for secrets on every pull request. Build, lint and tests are added once the tech stack is chosen.

Staging: TBD
