# Mistakes Log (append-only)
<!-- Format: - <date> | <problem> | <pattern> | Mistake: <what went wrong> | Fix/insight: <one line> | Revisit: <date> -->
- 2026-12-05 | ex01_variables | Python basics: f-strings | Mistake: wrote type({name}), using {} outside an f-string, which creates a set → printed <class 'set'> | Fix/insight: {} means "insert value" only inside f"..."; elsewhere it builds a set | Revisit: 2026-12-08
- 2026-12-05 | ex01_variables | Python basics: variables | Mistake: hardcoded age_months = 300 instead of calculating it from age | Fix/insight: derive values from variables so they update when the input changes | Revisit: 2026-12-08
