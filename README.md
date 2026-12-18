# @XIRUSMODZ BR Rank Glory — Pure Flask API (Web UI OFF · Unlimited Requests)

## Features
- **Brand:** `@XIRUSMODZ` everywhere (bio prefix `@XIRUSMODZ`, logs, service metadata)
- **Fixed Name Format:** `xɪʀᴜꜱ¹⁸ᴍᴏᴅᴢ⁸` — numbers (`¹⁸` and `⁸`) are 100% **FIXED**, only alphabet styling varies per bot for unique Garena registration
- **Custom Region Support:** Pass `region` in `/launch` (`IND`, `BD`, `ID`, `SG`, `PK`, `VN`, `TH`, `BR`, `ME`, `NA`, `US`, `TW`, `RU`, `SAC`, `CIS`, `EU`, `LK`)
- **Ticket System:** Every `/launch` returns a unique `ticket` (`TKT-XXXXXXXX`) used for `/data`, `/stop`, `/start`, `/restart`, `/pause`, `/resume`
- **Single-Target + FIFO Queue:** Only 1 target runs at a time; extra targets auto-queue and start automatically when the active target finishes
- **Auto-Complete (5 Consecutive No Match):** After 5 consecutive "no match found" timeouts, new matchmaking stops (`draining`), active UDP matches finish cleanly, final glory is locked, status becomes `completed`, and the next queued target starts automatically
- **No Request Limit & No Web UI:** Pure JSON Flask API

## Quick Start
```bash
pip install -r requirements.txt
# Optional C speedup (Linux VPS):
python3 setup_udp.py build_ext --inplace

python3 app.py
```

## Endpoints (8 Pure Flask APIs)
1. `POST/GET /launch` — `{"guild_id": "3057503429", "region": "IND", "count": 4}` -> returns `ticket`
2. `GET/POST /data/<ticket>` (add `?refresh=1` for live Garena refresh) -> full glory (`before_glory`, `after_glory`, `total_glory_given`), per-bot glory & match stats, `consecutive_no_match`
3. `POST/GET /stop/<ticket>` — stop target (or remove from queue) & auto-launch next queued target
4. `POST/GET /start/<ticket>` — start stopped/completed/failed/paused ticket
5. `POST/GET /restart/<ticket>` — restart workers & reset no-match streak
6. `POST/GET /pause/<ticket>` — pause bots
7. `POST/GET /resume/<ticket>` — resume bots
8. `GET /all` — total running, queued, completed, stopped, grand total glory, running ticket & queue list
