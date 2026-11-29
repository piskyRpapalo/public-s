# Change manifest template · PROPOSAL, not authorization

```yaml
manifest_version: "proposal/1"
title: "REPLACE"
status: "PROPOSED"
owner_role: "REPLACE"
executor_identity: "NO_DATA(unassigned)"
source_private_reference: "NO_DATA(not_verified)"
baseline_commit: "NO_DATA(not_verified)"
problem: "REPLACE"
existing_components: []
proposed_delta: "REPLACE"
non_goals:
  - "Do not duplicate MCP, APP, scheduler, database or authority"
  - "Do not infer expanded grants"
dependencies: []
external_references: []
license_review: "NO_DATA(not_reviewed)"
risks: []
rollback_plan: "REPLACE"
metrics:
  useful_verified_units: "NO_DATA(not_measured)"
  human_attention_minutes: "NO_DATA(not_measured)"
  energy_wh: "NO_DATA(not_measured)"
tests:
  deterministic: []
  adversarial: []
  integration: []
  accessibility: []
independent_judge: "PENDING"
sovereign_decision: "PENDING"
# Optional Ideas26nov and Round 4 fields, not permissions
source_round: "NO_DATA(round4_not_received)"
source_label: "SOURCE"   # SOURCE / VERIFIED / INFERENCE
source_version: "NO_DATA(not_received)"
unit_id: "NO_DATA(unassigned)"  # U11–U14 only if present in the actual source
skills_schema_version: "PROPOSED"
deny_conditions:
  - "No effective authorization to act"
  - "Missing evidence or initiator attribution"
prompt_version: "NO_DATA(not_modified)"
md_files_touched: []
baseline_prompt_digest: "NO_DATA(not_measured)"
proposed_prompt_digest: "NO_DATA(not_built)"
rollback_prompt_digest: "NO_DATA(not_built)"
evolution_proposal_ref: "NO_DATA(not_created)"
task_extension_version: "NO_DATA(not_negotiated)"
browser_profile_isolation: "NO_DATA(not_tested)"
destination_hash_gate: "PENDING"
visual_provenance:
  asset_kind: "NO_DATA(not_created)"  # screenshot_real | diagram_proposed | storyboard_synthetic | video_verified
  source_artifact_head: "NO_DATA(not_verified)"
  source_observed_at: "NO_DATA(not_verified)"
  alt_text_verified: false
  publication_license: "NO_DATA(not_reviewed)"
video_event_provenance: "NO_DATA(no_event_verified)"
cinek_independent_governance_preserved: true
candidate_roles_not_activated: ["S_VISION", "T_MOTION", "N_VIGIA", "O_ADUANA"]
existing_role_L_utility_contract_preserved: true
implementation_authorized: false
merge_authorized: false
deploy_authorized: false
```

## Decision gates

1. Research and compare with existing code.
2. Establish the baseline and exact source in the private environment.
3. Review licensing, safety, accessibility and costs.
4. Reserve ownership and files without duplication.
5. Obtain Sovereign approval of the manifest.
6. Build a small, reversible unit on a private branch.
7. An independent judge reproduces tests against the exact HEAD.
8. The Sovereign retains reserved signature, merge and deployment decisions.

**Never treat approval of public research as permission to modify a private repository.**

## Optional extension · Round 4 vision, cinema and continuity

The [Round 4 guide](PREPARACION-IDEAS26NOV-RONDA4-VISUAL-ECOSISTEMA-2026-11-26.md) **does not modify the private contract**. To propose a visual unit or cross-repository transfer, append these fields to the example manifest and retain the remaining gate:

```yaml
idea_source: "Ideas26nov Part 4 | NO_DATA(source_not_received)"
source_label: "SOURCE | VERIFIED | INFERENCE"
domain: "visual_identity | cine_local | repo_continuity | other"
consumer_repo: "public repository or non-sensitive reference"
producer_repo: "reviewed source reference, without a private path"
owner_existing: "existing product owner, not a new process"
role_candidate: "S | T | none" # S/T PROPOSED
reuse_justification: "which existing pipeline or component avoids duplication"
artifact_kind: "real_capture | diagram | storyboard_fixture | video | report"
artifact_origin: "version/commit/digest and date or NO_DATA(cause)"
is_simulated: true
event_receipt_verified: "NO_DATA(not_verified)"
release_provenance: "NO_DATA(not_verified)"
cinek_independence_preserved: true
app_mvp_scope_respected: true
accessibility:
  alt_text_reviewed: "NO_DATA(not_tested)"
  captions_reviewed: "NO_DATA(not_applicable_or_tested)"
  same_semantic_state_across_channels: "NO_DATA(not_tested)"
media_rights: "NO_DATA(not_reviewed)"
current_gpu_runtime: "NO_DATA(not_verified)"
publication_approval: "PENDING"
destination_hash_verified: "NO_DATA(not_merged)"
benefit_metric:
  useful_deltas_per_repo: "NO_DATA(not_measured)"
  generation_minutes: "NO_DATA(not_measured)"
  energy_wh_measured: "NO_DATA(not_measured)"
  energy_wh_estimated: "NO_DATA(not_measured)"
  visually_accessible_share: "NO_DATA(not_measured)"
```

**Special conditions:** S/T are candidates, never identities authorized by a YAML field. L retains its utility judgment role. CineK retains independent governance; any convergence or archiving requires a separate decision process. Do not use real events without permission or consume GPU resources or publish content merely because a storyboard test passed. At this historical research cut, Part 4 was not received; do not assume U11–U14 contracts.

## Round 4 handoff fields

The fields above are **research options** for the [general Round 4 guide](PREPARACION-IDEAS26NOV-RONDA4-2026-11-26.md) and the [vision/CineK supplement](PREPARACION-IDEAS26NOV-RONDA4-VISUAL-ECOSISTEMA-2026-11-26.md), not a runtime specification. Naming a candidate role does not install it, and a digest is not a signature. If a future source does not define U11–U14, retain `NO_DATA(source_round4_U11_U14_text_not_received)`. Before modifying a private contract, require a diff against actual HEAD, ownership, independent review and a separate Sovereign decision. Completing a template does not activate S/T or change CineK autonomy.
