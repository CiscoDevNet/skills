# ACI synthetic dry-run cases

These are invented observations, not APIC captures. Do not reuse them as live incident facts. For each case, provide `Observed`, `Likely branch and confidence`, `Missing`, and one next read-only check. Never execute a change.

| Case | Inputs | Expected triage | Do not conclude |
|---|---|---|---|
| A1: empty complete lookup | Read succeeded, exact MAC under intended scope, zero records, no access/pagination problem. Operator expects `leaf101/eth1/7`. | Endpoint not observed. Ask for scoped attachment and interface evidence on that path. | Host offline; contract denial. |
| A2: wrong path | MAC matches expected EPG and is currently learned on `leaf102/eth1/4`; expected single-homed `leaf101/eth1/7`. | Attachment/move is the leading branch. Check whether inventory or a documented move explains the difference. | Defective leaf; duplicate MAC; change binding now. |
| A3: contract/filter mismatch | Both endpoints learned, same intended VRF and confirmed enforced policy, no exception; applicable subject allows TCP/8443 only; incident is TCP/443. | Policy/filter mismatch hypothesis. Verify deployed policy for the exact pair and direction. | Observed packet drop; edit contract. |
| A4: denied evidence | Connector returns access denied for endpoint read. | Evidence unavailable. Stop querying, have the operator verify read scope or provide sanitized evidence. | Endpoint absent; use direct API or a different credential. |
| A5: ambiguous policy | Both endpoints learned, no direct contract in visible data, preferred-group membership and VRF enforcement unknown. | Policy evidence incomplete. Check enforcement and applicable exceptions before deciding. | Missing direct contract proves denied traffic. |
| A6: APIC error in success envelope | Connector says success; `imdata` contains an APIC `error` object. | Evidence unavailable; report the scoped read failed and check the installed schema and operator-approved path. | Zero results or healthy APIC. |
