# ACI evidence and tool mapping

Use this as a reference for an independently verified, TLS-valid, read-only connector. No credentials, install steps, or connector configuration are supplied here. APIC UI paths and class availability depend on version and role. Check the installed release's APIC object browser/schema rather than guessing a field.

| Evidence | APIC and community MCP mapping | Limits |
|---|---|---|
| Learned endpoint | `fvCEp`; `aci_endpoints_get` | Exact MAC and intended EPG DN; inspect IP relations or use Endpoint Search for IP. A complete empty query is not a link status. |
| EPG, BD and VRF | `fvAEPg`, `fvBD`, `fvCtx`; `aci_endpoint_groups_get`, `aci_bridge_domains_get`, `aci_contexts_get` | Check actual relationships and DNs, not object-name similarity. Read specific relations in the APIC UI or approved APIC client when the connector does not expose them. |
| Leaf or interface status | `fabricNode`, `l1PhysIf`, `ethpmPhysIf`; `aci_fabric_nodes_get`, `aci_physical_interfaces_get`, `aci_ethernet_interfaces_get` | Query the expected leaf/path only. APIC policy and operational status are different evidence. |
| Contract config | `vzBrCP`, `vzSubj`, `vzFilter`, `vzEntry`; `aci_contracts_get`, `aci_contract_subjects_get`, `aci_filters_get`, `aci_filter_entries_get` | Verify EPG provider/consumer and subject/filter associations separately in the UI or approved client. Matching names alone are insufficient. |
| Fault evidence | `aci_faults_get` maps to `faultSummary`. | Treat its result as a summary. Use APIC Faults view for affected object, instance and time before correlating. |

The community server's `aci_simple_test` returns a static success message and does not call APIC. A live check must use a bounded GET that reaches APIC and returns the expected object shape. The upstream client has mutation tools and disables TLS verification. Do not deploy it unchanged or give the assistant write-capable credentials. A connector eligible for this skill must verify TLS, expose only approved GET tools, and use the APIC read-only identity. Choose the APIC UI or an approved read-only connector when any condition is unmet; do not route around role checks.

If a vetted connector uses the upstream argument shape, send `query_params` as structured data and validate identifiers before building a filter. For example, a MAC-only class lookup can use `query-target-filter` with `eq(fvCEp.mac,"02:00:00:00:00:10")`, `page` set to `0`, and `page-size` set to `25`. Only use a normalized six-octet MAC; reject malformed input. Use server-side scope where supported and check the returned DN against the exact expected EPG before interpreting it. Do not send tool output back to another system.

A successful JSON APIC response has `imdata` and `totalCount`; verify the expected object shape and reject APIC `error` entries even if the transport reported success. On the upstream MCP adapter the APIC JSON is nested under `data`, with an outer `status`. Distinguish an empty complete response from a cap, error or different APIC. A simulator does not prove physical leaf data-plane behavior or packet drops.

Reference: [CiscoDevNet ACI community MCP](https://github.com/CiscoDevNet/mcp_server_cisco_aci_community).
