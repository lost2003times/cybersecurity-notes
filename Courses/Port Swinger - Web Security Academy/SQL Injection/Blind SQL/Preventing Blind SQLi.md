**Fix:** parameterised queries — the only thing that actually stops it.
- **Always applies:** least-privilege DB account, hash passwords.
- **Per-technique mitigations (weak — only limit that one channel):**
    - Conditional responses → make responses identical
    - Conditional errors → suppress/generic errors
    - Time delays → (no clean app-level block; relies on query structure)
    - Out-of-band (OAST) → block outbound DNS/HTTP from the DB server
- **Key lesson:** every blind technique just removes the *visible output* an
  attacker needs. Hiding one channel (errors, response diff) makes them pivot
  to another (time, OAST). Only parameterisation closes the hole.