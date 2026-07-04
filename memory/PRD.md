# LumixTrade — PRD

## Phases completed
- Phase 0: Deploy as-is
- Phase 1: Diagnostic + commercial tuning
- Phase 2: Entry Quality Engine
- Phase 3 / Module 1: Market Regime Detection
- Phase 3 / Module 2: Multi-Timeframe Alignment
- Phase 3 / Module 3: Adaptive Take Profit Engine
- Phase 3 / Admin Control Center (UI parity)
- **Plan B — Trade-Frequency Unblock + Profitability Restore (2026-07-04)** ← this session

## Plan B changes (2026-07-04)

**Goal:** Unblock trade frequency (target 8–15 sig/day) and restore profitability (target PF ≥ 1.4, WR ≥ 42%). Zero UI changes; backend + config only.

### P0 — Trade-frequency unblock
| # | File | Change | Why |
|---|---|---|---|
| P0-1 | `engine_config.py:180-181` | `min_alignment_pct: 60 → 45` | Old 60% required ADX ≥ 22 on H1 simultaneously — unreachable in ~65% of hours. 45% ≈ "any 2 of 4 TFs" agree. |
| P0-2 | `engine_config.py:184` | `htf_ltf_disagreement_reject: True → False` | D1↔M15 disagreement is normal on trend-continuation pullbacks; alignment %-gate already filters counter-trend garbage. |
| P0-3 | `engine_config.py:42, 301-307` | Global `min_score` 70→65; metals 75→68; majors 75→65; USDCAD 72→62 | Coupled with P0-4 fix, restores achievable ceiling. |
| P0-4 | `quality_score.py:219, 289-301` | Exclude `spread` weight from denominator when `spread_at_fill=None` | Signal-gen time never has live spread → the 10-pt factor was capping achievable score at 90/100 while metals@75 threshold was set. |
| P0-5 | `engine_config.py:58` | `metals_blocked_sessions: ["asia"] → []` | Opens 8 hours/day of gold/silver that were completely killed. |
| P0-7 | `server.py:2691-2723` | SL-cluster lockout tuned: `2 SL / 90m → 120m lockout` **→** `3 SL / 60m → 45m lockout` | Old rule locked recovering pairs for 2h at a time; new rule needs 3 SLs (clear evidence) and locks only 45m. |

### P1 — Profitability restore
| # | File | Change | Why |
|---|---|---|---|
| P1-1 | `engine_config.py:197` | `adaptive_tp.enabled: False → True` (defaults) | Priority-ordered TP by market structure (structure → swing → SR → ATR → static). Wins run to next structural high instead of capping at 2.5R. |
| P1-2 | `engine_config.py:250, 278, 284` | `adaptive_sl.enabled: False → True` incl. `break_even @ 1.0 RR` and `trailing @ 1.5 RR / 1.0×ATR` | Break-even at 1R saves half of losers that reached 1R first. Trailing locks-in winners. |
| P1-3 | `server.py:2786-2801` | Wire `recent_win_rate` (last 20 closed trades) into `adaptive_lot()` | Was hardcoded `None` → streak_mult pinned at 1.0×. Now bot naturally reduces size 0.7× during losing streaks, upsizes 1.10× during winning streaks. |
| P1-6 | `server.py:1056-1076` | Bridge close heuristic: positive PnL never classified as `sl_hit` | Previously winners on trailed SL could be misclassified → falsely triggering instrument cooldown → killing recovering pairs. |

### Files touched (backend only, 3 files)
- `/app/backend/engine_config.py` — Plan B P0-1, P0-2, P0-3, P0-5, P1-1, P1-2
- `/app/backend/quality_score.py` — Plan B P0-4
- `/app/backend/server.py` — Plan B P0-7, P1-3, P1-6

### Verified live (via `/api/admin/engine-config`)
```json
{
  "min_score": 65, "near_miss_lower": 60,
  "metals_blocked_sessions": [],
  "mtf.min_alignment_pct": 45, "mtf.htf_ltf_disagreement_reject": false,
  "adaptive_tp.enabled": true, "adaptive_sl.enabled": true,
  "adaptive_sl.break_even.enabled": true, "adaptive_sl.trailing.enabled": true,
  "symbol_overrides": {
    "XAUUSD": {"min_score": 68}, "XAGUSD": {"min_score": 68},
    "EURUSD": {"min_score": 65}, "GBPUSD": {"min_score": 65},
    "USDCAD": {"min_score": 62}
  }
}
```

### Regression status
- Lint: 0 errors (`server.py`, `engine_config.py`, `quality_score.py`).
- Backend: healthy, `/api/health` → `{"status":"ok","version":"1.8.1"}`.
- Scheduler: ticking every 3 min (verified in `backend.err.log`).
- Quality-score smoke test: reachable ceiling restored — `available_weight` correctly = 90 when spread unknown; new `missing_history.spread=True` telemetry field surfaces.
- Zero UI changes; zero DB schema changes; zero endpoint signature changes.

### Deferred (Plan B P2/P3 candidates for future)
- Preset system in EngineConfig (Aggressive / Balanced / Conservative / Turbo)
- Global kill-switch + force-rescan admin button
- News-calendar editor UI
- Per-symbol expectancy tracker with auto-shutoff
- Move noisy-hours + xag_sl_multiplier from hardcoded to engine_config
- User Journal / per-pair WR heatmap / backtest report viewer

## Phases completed (prior sessions)

## Admin Control Center (NEW, 2026-01)

**File touched:** `/app/frontend/src/pages/app/EngineConfig.tsx`. **New backend endpoints:** `/api/admin/recent-rejections` and `/api/admin/recent-signals`.

### Tabs in the Engine Configuration page (now 9 total):
| Tab | Module / Phase | Status |
|---|---|---|
| SCORE | Phase-1 weights + thresholds (now 8 weights incl. `entry_confirmation`) | extended |
| COOLDOWN | Phase-1 cooldown + active sessions | unchanged |
| FILTERS | Phase-1 sessions + daily-bias + ATR ratio | unchanged |
| PER-SYMBOL | Phase-1 per-symbol overrides | unchanged |
| **ENTRY-Q** | **Phase-2 — Entry Quality Engine** | NEW |
| **REGIME** | **Module 1 — Market Regime Detection** | NEW |
| **MTF** | **Module 2 — Multi-Timeframe Alignment** | NEW |
| **ADAPTIVE-TP** | **Module 3 — Adaptive Take Profit Engine** | NEW |
| TELEMETRY | Cross-module rejection stats | unchanged |

### Each new tab includes:
- **Master enable/disable toggle**
- **Hero stat cards** (engine status, key thresholds, counts)
- **Configuration controls** — toggles, number inputs, selects, list inputs
- **Per-symbol overrides editor** (Adaptive TP, Market Regime symbol_preferences)
- **Save button** — sends a recursive partial patch via existing `PUT /api/admin/engine-config`
- **Live diagnostic widget** — counts + per-pair breakdown + last-10 example rejections (via new `/api/admin/recent-rejections?filter=<module>`)
- **Adaptive-TP tab** additionally shows per-strategy usage from last 30 signals (`/api/admin/recent-signals`)

### Shared widgets:
- `<LiveRejections filter="..." />` — pulls `filter-stats` + `recent-rejections` for any module
- `<SymbolOverridesEditor>` — generic per-symbol matrix editor (used by Adaptive TP; designed to be reusable for Modules 4-7)

### Verified live on preview:
- Lint clean (only pre-existing useEffect warnings, no new ones)
- Webpack compiled successfully
- 5 tabs screenshotted end-to-end:
  - SCORE shows new `ENTRY_CONFIRMATION=15` weight; sum=100 balanced
  - ENTRY-Q shows master toggle, all 4 sub-modules, metals + forex profiles
  - REGIME shows 6 regimes (5/6 on, low_volatility default OFF), all 9 symbols in preference editor
  - MTF shows D1/H4/H1/M15 rows + 3 global gates + live monitor
  - ADAPTIVE-TP shows priority editor, 8 params, partial-TP table, trailing controls, symbol overrides matrix, live strategy-usage widget
- Login via admin@bot.com/password works through the rendered shell

## Pattern established for future modules (4–7)
Every new module from this point forward will ship with:
1. Self-contained backend file (`<module>.py`)
2. Recursive-mergeable config block in `engine_config.py`
3. Persisted diagnostics on every scan
4. **Dedicated Admin tab** in `EngineConfig.tsx` with: master toggle → config controls → per-symbol overrides (if applicable) → save button → live monitor section (using `<LiveRejections filter="<module>" />`).

## Production deploy notes
- Frontend bundle now includes 4 new tabs (no other route changes).
- 2 new backend endpoints (`/api/admin/recent-rejections`, `/api/admin/recent-signals`) — both admin-only, read-only, safe to deploy.
- Backward compatibility: all new tabs work even when their config block is missing from the DB (defaults from `DEFAULT_CONFIG` auto-apply).

## Backlog
- Module 4+: pending user spec — UI will be added in the same shape automatically
- P2: A unified "Pipeline" overview tab showing the full funnel (signal → regime → mtf → entry_quality → score → adaptive_tp) for any single bot's last scan
