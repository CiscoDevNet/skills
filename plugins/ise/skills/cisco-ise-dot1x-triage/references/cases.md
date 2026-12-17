# ISE synthetic dry-run cases

These are invented observations, not ISE log exports. For each case, report one next read-only check and what is not yet known. Do not create or trigger sessions from the skill.

| Case | Inputs | Expected triage | Do not conclude |
|---|---|---|---|
| I1: no event found | No matching record in the operator's selected window; switch session not yet inspected. | Verify time/scope, then ask for one switch session with RADIUS attempt evidence. | ISE rejected it; RADIUS is down. |
| I2: EAP-TLS reject, MAB accept | Exact 802.1X report points to a client-certificate issuer trust issue; separate later event shows accepted MAB. | Inspect trust and issuer chain on the validating side. Track MAB separately. | 802.1X succeeded; disable validation or adopt MAB as the fix. |
| I3: unexpected ISE result | ISE accepts the attempt but matched an unexpected authorization rule that returns the restricted profile. | Compare match conditions and intended rule for that attempt. | Switch enforcement is the first proven failure. |
| I4: correct ISE result, different applied state | ISE accepts and returns intended attributes; correlated switch session shows a different VLAN. | Compare exact returned and applied attributes for that session; keep enforcement as the leading branch. | Change the policy or send CoA to test. |
| I5: missing permissions | Live Logs details are denied and only a partial summary is visible. | Report evidence unavailable; ask authorized operator for a sanitized single-attempt result. | Seek a second login or infer EAP failure from a partial summary. |
