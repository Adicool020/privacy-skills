---
name: breach-response-playbook
description: "Act fast and in the right order when an account or dataset is exposed."
---

# Breach Response Playbook

Act fast and in the right order when an account or dataset is exposed.

## Workflow

1. Secure the email account first; it resets everything else.
2. Rotate passwords from a clean device, starting with finance and identity.
3. Revoke sessions and API tokens; password change alone may not end them.
4. Check forwarding rules and filters attackers add to hide their tracks.
5. Monitor for reuse of leaked data and document what was exposed, when.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Protect your own data and data you are entrusted with. Privacy hygiene is not a license to evade lawful obligations or other people's consent.
- Document what was actually tested, with dates and versions, so results stay reproducible.
