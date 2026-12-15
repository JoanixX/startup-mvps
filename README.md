# startup-mvps

Static landing pages and small interactive demos for four startup ideas, built for market validation. All data is fictitious; there is no backend and no form sends data anywhere.

| Path | Idea | Source |
|---|---|---|
| `/erp/` | Zarpa: ERP migration with role-based training for SMBs | `mvp/erp` |
| `/oficios/` | Oficia: verified home-repair technicians for building managers | `mvp/oficios` |
| `/house/` | Kasaviva: visual budget planner for staged self-construction | `mvp/house` |
| `/cam/` | Fluxia: non-biometric footfall and queue analytics for malls | `mvp/cam` |

Each folder is the `dist/` output of a Vite + React + TypeScript project built with `base: './'`, so it works under any path. GitHub Pages serves this repository from `main` / root; `.nojekyll` disables Jekyll processing.

Live: https://joanixx.github.io/startup-mvps/
