---
sort: 8
title: MC Software Releases
---

# MC Software Releases

This page lists the current release for the MC software stack to be used in
GRID productions.

The current production release for MC is `O2PDPSuite::MC-prod-2026-v18-1`. ([Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite-MC-prod-2026-v18.md))

## Stable MC Software Releases

<!-- release-table:start -->

| Version                         | Status  | Date       | Comments                                                                                       |
|---------------------------------|---------|------------|------------------------------------------------------------------------------------------------|
| `O2PDPSuite::MC-prod-2025-v1-2` | Stable  | —          | Produced from master/dev                                                                       |
| `O2PDPSuite::MC-prod-2025-v2-1` | Stable  | 30/06/2025 | Produced from master/dev                                                                       |
| `O2PDPSuite::MC-prod-2025-v3-1` | Stable  | 04/07/2025 | Produced from MC-prod-2025-v2 by cherry-picking [#2042](https://github.com/AliceO2Group/O2DPG/pull/2042) and [#2045](https://github.com/AliceO2Group/O2DPG/pull/2045) |
| `O2PDPSuite::MC-prod-2025-v4-1` | Stable  | 15/07/2025 | Produced from daily tag `O2DPGSuite::daily-20250715-1012-1`. Fixes for special runs. |
| `O2PDPSuite::MC-prod-2025-v5-1` | Stable | 18/07/2025 | Produced from daily tag `O2DPGSuite::daily-20250718-0000-1`. Fixes for special runs / AOD production tags. |
| `O2PDPSuite::MC-prod-2025-v9-1` |        | 06/08/2025 | Produced from daily tag `O2DPGSuite::daily-20250806-0000-1`. Fixes for 2tag/Geant4 modulefiles. |
| `O2PDPSuite::MC-prod-2025-v10-1` | Stable | 02/09/2025 | Produced from daily tag `O2DPGSuite::daily-20250902-0000-1`. |
| `O2DPGSuite::MC-prod-2025-v12-1` | Stable | 01/10/2025 | Produced from daily tag `O2DPGSuite::daily-20251001-0000-1`. [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite%3A%3AMC-prod-2025-v12.md) |
| `O2DPGSuite::MC-prod-2025-v13-1` | Stable | 10/10/2025 | Produced from daily tag `O2DPGSuite::daily-20251010-0000-1`. [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite%3A%3AMC-prod-2025-v13.md) |
| `O2DPGSuite::MC-prod-2025-v15-1` | Stable | 03/12/2025 | Produced from daily tag `O2DPGSuite::daily-20251203-0000-1`. [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite%3A%3AMC-prod-2025-v15.md) |
| `O2DPGSuite::MC-prod-2025-v16-1` | Stable | 17/12/2025 | Produced from daily tag `O2DPGSuite::daily-20251217-0000-1`. [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite%3A%3AMC-prod-2025-v16.md) |
| `O2DPGSuite::MC-prod-2026-v1-1` | Stable | 06/01/2026 | Produced from daily tag `O2DPGSuite::daily-20260106-0000-1`. [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite%3A%3AMC-prod-2026-v1.md) |
| `O2DPGSuite::MC-prod-2026-v2-1` | Stable | 01/02/2026 | Produced from daily tag `O2DPGSuite::daily-20260201-0000-1`. [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite%3A%3AMC-prod-2026-v2.md) |
| `O2DPGSuite::MC-prod-2026-v3-1` | Stable | 05/02/2026 | Produced from daily tag `O2DPGSuite::daily-20260205-0000-1`. Fix of crash in external generators. [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite%3A%3AMC-prod-2026-v3.md) |
| `O2DPGSuite::MC-prod-2026-v4-1` | Stable | 23/02/2026 | Produced from daily tag `O2DPGSuite::daily-20260223-0000-1`. TPC drift-time improvements in O2DPG. [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite%3A%3AMC-prod-2026-v4.md) |
| `O2DPGSuite::MC-prod-2026-v5-1` |       | 25/03/2026 | Produced from daily tag `O2DPGSuite::daily-20260325-0000-1`. [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite%3A%3AMC-prod-2026-v5.md) |
| `O2DPGSuite::MC-prod-2026-v6-1` | Problem with AOD corruption | 24/04/2026 | Produced from daily tag `O2DPGSuite::daily-20260424-0000-1`. FIT digi settings. AOD rewrite bug fix. AOD MC label fix (embedding). [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite%3A%3AMC-prod-2026-v6.md) |
| `O2DPGSuite::MC-prod-2026-v7-1` | More AOD MC corruptions | 06/05/2026 | Produced from daily tag `O2DPGSuite::daily-20260506-0000-1`. Fix of problem in AODBcRewriter (corrupted MC particle data). [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite%3A%3AMC-prod-2026-v7.md) |
| `O2DPGSuite::MC-prod-2026-v8-1` | More AOD MC corruptions | 06/05/2026 | Produced from daily tag `O2DPGSuite::daily-20260522-0000-1`. Fix more problems in AODBcRewriter (non-joinable MC tables). [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite%3A%3AMC-prod-2026-v8.md) |
| `O2DPGSuite::MC-prod-2026-v9-1` | stable | 12/06/2026 | Produced from daily tag `O2DPGSuite::daily-20260612-0000-1`. Fix more problems in AODBcRewriter (non-joinable MC tables). [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite%3A%3AMC-prod-2026-v9.md) |
| `O2DPGSuite::MC-prod-2026-v10-1` | Stable | 29/06/2026 | Produced from daily tag `O2DPGSuite::daily-20260629-0000-1`. FIT crosstalk effect in digitization. [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite%3A%3AMC-prod-2026-v10.md) |
| `O2PDPSuite::MC-prod-2026-v11-1` | Stable | 29/07/2026 | Produced from daily tag `O2PDPSuite::daily-20260729-0000-1`. First release cut and documented by the new agentic mc-release pipeline. [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite-MC-prod-2026-v11.md) |
| `O2PDPSuite::MC-prod-2026-v12-1` | Stable | 17/09/2026 | Produced from daily tag `O2PDPSuite::daily-20260917-0000-1`. New TPC calibration access. O2DPG taken from commit 90c0a3d259: the anchoring point is shifted past the ITS ramp-up, and 2-tag anchored MC works again. [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite-MC-prod-2026-v12.md) |
| `O2PDPSuite::MC-prod-2026-v13-1` | Stable | 29/09/2026 | Produced from daily tag `O2PDPSuite::daily-20260929-0000-1`. [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite-MC-prod-2026-v13.md) |
| `O2PDPSuite::MC-prod-2026-v14-1` | Stable | 02/11/2026 | Produced from daily tag `O2PDPSuite::daily-20261102-0000-1`. [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite-MC-prod-2026-v14.md) |
| `O2PDPSuite::MC-prod-2026-v15-1` | Stable | 22/11/2026 | Produced from daily tag `O2PDPSuite::daily-20261122-0000-1`. Fixes the pile-up in the collision context of anchored MC (O2-7330) and anchored jobs that could run the reconstruction without the anchored settings (O2-7359). MC-prod-2026-v16 is a duplicate of this release and should not be used. [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite-MC-prod-2026-v15.md) |
| `O2PDPSuite::MC-prod-2026-v17-1` | Superseded | 14/12/2026 | Produced from daily tag `O2PDPSuite::daily-20261214-0000-1`. Intermediate release, not announced. p–O MC has mirrored beam directions (O2-7413); use `O2PDPSuite::MC-prod-2026-v18-1`. [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite-MC-prod-2026-v17.md) |
| `O2PDPSuite::MC-prod-2026-v18-1` | current | 16/12/2026 | Produced from daily tag `O2PDPSuite::daily-20261216-0000-1`. Fixes the beam directions of p–O MC (O2-7413). Replaces the intermediate MC-prod-2026-v17-1. [Release notes](https://github.com/sawenzel/MCReleasePrototype/blob/main/releases/release-notes/release-notes-O2PDPSuite-MC-prod-2026-v18.md) |

<!-- release-table:end -->
