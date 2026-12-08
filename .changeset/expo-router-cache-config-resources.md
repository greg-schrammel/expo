---
'expo-router': patch
---

Reuse the parsed linking config in `getStateFromPath` while the config and the current segments stay the same.
