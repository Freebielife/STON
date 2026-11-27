# STON Observatory

## О проекте / токене

STON — утилитарный токен децентрализованной биржи STON.fi в сети TON. Согласно документации проекта, долгосрочный стейкинг STON обеспечивает участие в управлении протоколом через ARKENSTON и получение GEMSTON. STON.fi также предоставляет обмен и пулы ликвидности.

Краткое описание по указанным первичным источникам.

Источники (проверены 2026-11-27):

- <https://ston.fi/tokens/ston>
- <https://docs.ston.fi/>
- <https://app.ston.fi/staking>
- <https://tonapi.io/v2/jettons/EQA2kCVNwVsil2EM2mB0SkXytxCqQjS4mttjDpnXmwG9T6bO>

Generated from https://github.com/Freebielife/TON-Observatory-Template.

Run python3 -m scripts.refresh_observatory; python3 build.py; python3 verify.py.
Publish index.html in TON Sites only after independent on-chain verification.
The bundled snapshot contains independently collected data; unavailable sections and partial history are explicitly marked. The trade feed covers three verified direct STON/TON pools in `project.json`; indexed additional pairs appear in the liquidity section.
The staking link points to the official frontend. On-chain staking quantities are not inferred from the frontend.
The update workflow supports dispatch from the existing scheduler; no new scheduler registration is installed by this repository.

Foundation version: 1.3.0. Holders show 10, expandable to top 20.
`project.json` is the per-project specification. Contract/pool/precision changes require regenerating from the factory; do not reuse another token's snapshot.
Run `python3 build.py` for an atomic bundle and `build/report.json` size report.
No external fonts, scripts or images are needed to render the saved page. Fresh data checks and manual wallet lookups require network access.
Cloudflare dispatch registration and GitHub repository access remain separate deployment steps. No credentials go into HTML.
