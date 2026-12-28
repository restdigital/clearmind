# Changelog

## 1.1.0 (2026-12-28)
- Shorter: 12 numbered rules, 711 words instead of 1,937. Fewer rules to follow, same goal.
- Firmer verdicts: the agent picks, never hands the choice back, and says plainly when the user is wrong.
- Rare cases (health, law, money, distress, pasted secrets, destructive commands) move to `references/rare-cases.md`, opened only when needed.
- The published benchmarks were run on an earlier version and have not been rerun on 1.1.0.

## Benchmarks (2026-12-13)
- Published results are now Claude Opus 5.5, high effort.

## 1.0.2
- Make mode commands work as plain chat instructions across models and document the app-specific slash shortcuts.

## 1.0.1
- Add direct /clearmind on, off and status commands for Claude Code.
- Show a voice-dictation comparison in a table and report measured output tokens.

## 1.0.0 (2026-12-12)
- First release: reads long dictated messages, keeps the last self-correction, misses no request, gives an honest verdict, answers short and structured, proves what it claims.
- Test bench in bench/: length counted by script, judge scores content only.
