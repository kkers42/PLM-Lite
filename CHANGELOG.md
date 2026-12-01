# Changelog

Versions use `MM.mmm.ppp` (major . version . patch). See AGENTS.md rule 1.

## 02.002.002 — in progress
- Corrected the recorded version to 02.002.002. Package metadata, `__version__`, the desktop
  GUI and README had said "3.0.0" by mistake.
- Added AGENTS.md / CLAUDE.md / GEMINI.md project rules for all AI tools.
- Workstation agent: checked-out working copies can go to a configurable folder
  (`PLMLITE_TEMP_DIR`, e.g. `D:\PLMTemp`); default is still `%USERPROFILE%\PLMTemp` (#2).
