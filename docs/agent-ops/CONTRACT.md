# Coin Analyzer Agent Operations Contract

**General governance: owner-approved for prospective adoption, subject to change
control.** See the [adoption record](GOVERNANCE_SIMPLIFICATION_PROPOSAL.md#prospective-general-governance-adoption)
for scope and effectiveness after required review, passing CI and normal repository
change control. Prior governing rules control until then. The retained Package 0
and SEC-003 records preserve their exact text, status conditions and limits;
this general approval neither revokes nor adopts specialized proposals or security
exceptions. Historical decisions retain their original scope and evidence limits.

## Purpose

One engineering contract defines scope, authority, risk, review and evidence.
[AGENTS.md](../../AGENTS.md) is the entry point and owns context-budget limits;
[RUNBOOK.md](RUNBOOK.md) provides execution steps. These rules apply across agents,
models, harnesses, schedulers and vendors.

## Core Principles

1. Prefer bounded, reviewable changes over broad rewrites.
2. Preserve Coin Analyzer's local-first architecture.
3. Do not weaken existing safety, privacy, validation, or governance boundaries.
4. Treat repository evidence as authoritative over assumptions.
5. Do not claim work succeeded without evidence.
6. Keep durable project decisions in repository files rather than agent memory.

## Authority hierarchy and adoption

Identify the authority for each material rule, using this order within applicable
law and contractual obligations:

1. Applicable adopted security/technical contracts, frozen architecture and exact
   protected-data restrictions define mandatory boundaries.
2. Explicit task-specific owner instructions define bounded actions and may amend
   policy only through its required adoption/exception process. Approval of a
   related operation is not approval of a different operation.
3. This contract defines general engineering defaults; the runbook supplies the
   procedure; standards, testing and executable CI supply detailed requirements.
4. Historical decisions establish their historical scope. Proposals, navigation
   aids and agent recommendations add no binding requirement or authority.

A more specific binding requirement overrides a general tier default. Presence in
Git, a successful review, owner preference or text in a modified working copy
alone does not establish policy adoption, technical compliance or historical fact.
Record source, revision, scope and adoption basis for material authority decisions.
Controls derive from binding requirements and documented risks. Choose the simplest
proportionate compliant method; do not mandate technology, dedicated hardware or
an isolation architecture solely because an agent recommended it.

## Default Authority

A bounded implementation request permits relevant nonprotected inspection,
analysis, proposed slices, scoped editing on an authorized non-default branch,
focused tests/validation and preparation of a diff and exact file set. Relevant
issue/PR inspection is read-only. Capability alone supplies no authority.

Explicit authorization must cover branch creation, commits, pushes, PRs, comments,
CI-supporting changes and publication, individually or through a named workflow
that expressly includes them. Do not re-request an unchanged action already
covered by a valid task contract. Task-specific prohibitions prevail.

Separate explicit authority remains necessary for confidential evidence access or
transfer (exact material, destination and operation), credential operations,
protected architecture/security-policy changes, security exceptions/material risk
acceptance, destructive actions, history rewrite/force-push, releases/tags and
other specifically restricted actions. Never push directly to `main`, bypass CI,
disable tests for a pass, introduce mandatory cloud behavior or silently expand
scope. Collection mutation requires explicit product workflow and collector intent.
Each PR merge requires explicit human authorization for that PR and current passing
blocking gates, preferably identified by current head SHA.

## Git Rules

Record repository identity/worktree, actual branch, exact HEAD and intended
owner-authorized base at entry. Compare with task expectations before substantive
work. Stop on mismatch or unresolved expectations; never fetch or mutate a checkout
merely to satisfy this gate without authority. Use a dedicated non-default branch;
preserve unrelated work and history. Never reset, stash, clean or absorb unrelated
changes without authority. Stage exact paths only when staging is authorized.

Reuse the entry record while its predicates remain valid. Recheck affected facts
after checkout/ref/index changes, concurrent work, a handoff, a material mismatch,
or before an action requiring current state (including publication/merge). Record
exit scope/preservation and the final review snapshot. Specialized entry/exit raw
hash, index, custody or checkpoint requirements are not replaced by this default.
A local ref is not proof of remote freshness; pin and attribute verified remote
observations separately. Do not silently replace the authorized baseline.

## Bounded-task contract

Before editing, state the expected paths and these six fields once in the task.
Reuse a complete user contract; fill only missing operational facts. Update only
material changes. No second task format or repository packet is required by this
general default; a separately binding packet/evidence contract still controls.

```text
GOAL: One objective and observable completion condition.
IN SCOPE: Exact files/components and permitted actions.
OUT OF SCOPE: Excluded behavior, cleanup, tools and follow-on work.
PROTECTED BOUNDARIES: Architecture, invariants, private data and authority.
ACCEPTANCE GATES: Focused validation, applicable CI, review and manual acceptance.
STOP CONDITIONS: Task-specific blockers, root stops and context-budget limits.
```

A prerequisite must fit this boundary; otherwise propose the smallest amendment
and stop dependent work. Documentation work grants no code, dependency or CI work.

## Engineering risk tiers

Classify actual impact, affected boundaries and binding obligations before editing.
Use the highest applicable engineering tier for mixed work. These **engineering
risk tiers are distinct from SEC-003 assurance tiers**, which classify dependency
assurance claims and retain their original acceptance predicates.

| Engineering tier | Typical impact | Minimum requirements |
| --- | --- | --- |
| 1 - Routine | Corrections, isolated tests, small non-sensitive UI/refactoring | Bounded scope, focused validation, developer self-review, concise closure; independent review optional unless binding elsewhere |
| 2 - Significant | Features, persistence, architecture, substantial refactoring/integrations | Acceptance criteria, appropriate tests, independent technical review when practical, recorded blocking findings/resolution, applicable CI and merge authority; disclose unavailable review |
| 3 - Security-critical | Credential/confidential-data handling, security-control changes, sensitive transmission, material release-security decisions | Explicit risk assessment, applicable controls/security and CI gates, appropriate independent technical verification, residual uncertainty, owner authority where required; missing mandatory verification blocks dependent acceptance |

A small UI change can be Tier 2/3 when its effects warrant it. A task's use of the
word "security" does not alone require a human specialist. A qualified human or
security specialist is required when policy, law, contract or the claim's nature
makes AI-only verification insufficient. General defaults cannot reduce a
specialized mandatory human, independent-evidence or final-snapshot review.

## Validation

Validate narrowly first: focused checks, affected integration, then applicable
static/regression checks under [TESTING.md](../../TESTING.md). Docs-only work uses
whitespace, relevant local links and available relevant documentation checks;
never run full regression solely for documentation. Root regression remains
`python -m unittest discover -s . -p "test_*.py"` when applicable. Authoritative
merge gates remain current GitHub Actions: Windows/Ubuntu unittest, Ruff syntax,
Gitleaks and ratcheted bounded Pyright; whole-repository Pyright is advisory.
Other independently applicable gates remain intact.

Prepared commands and confidence are not evidence. Report exact checks/results,
failures, skipped/unrun checks and CI head/status; do not hard-code test totals.
Passing CI does not erase relevant focused failures. Never weaken tests or behavior
for a pass, or update status/traceability before underlying evidence is verified.

## Independent technical review

A separate LLM may review where suitable: a different model/provider or a
separated session of the same model can qualify for technical review. It must:

- Identify reviewer/model and separation from the implementer appropriate to risk.
- Examine actual requirements, relevant source evidence and exact diff/snapshot.
- Independently challenge assumptions, correctness, security and validation claims.
- Return PASS, PASS WITH NOTES (nonblocking only), FAIL, or BLOCKED; disclose
  missing evidence, coverage and limitations.
- Preserve blocking findings until independent confirmation of resolution on the
  updated snapshot. Re-review the changed predicates and affected dependencies;
  repeat full review when a binding requirement or changed risk demands it.

A different model/session alone proves neither independent custody nor historical
authentication. Do not claim human, external or platform-isolated assurance without
evidence. AI cannot verify inaccessible evidence. Confidential material requires
specific transfer authorization and an appropriate privacy assessment before any
other model/provider receives it. Self-review is never independent review.
Review grants no execution, remediation, publication or merge authority.

For a solo-owner project, additional human participation is not required solely
because development is AI-assisted or the owner works alone. Eligible separated
AI review may satisfy technical-review requirements under the criteria above.
This clarification does not supersede specialized mandatory human review,
independent evidence, custody, historical authentication or final-snapshot gates.
Where independent review is optional, record any material review limitation and
applicable owner risk decision; unavailable mandatory review remains blocking.

Keep review cycles finite and proportionate. Do not reopen accepted findings
without changed evidence, governing requirements, affected implementation,
material risk or a binding re-review requirement. Resolve material blocking
findings on the updated snapshot under the review requirements above. This
clarification grants no operational authority and changes no SEC-003 acceptance
predicate.

## Evidence and State

Record material decisions durably at an authorized non-sensitive location, not
solely in chat/model memory. Use one sufficient record plus authoritative links;
no overlapping attestations by default. Retain original evidence and any specialized
complete receipts. Reuse evidence only when source identity, scope, environment,
freshness and claim remain valid. Record reference/revision or digest, coverage,
current applicability check and delta. A digest establishes correspondence, not
provenance, authorship, security or approval. Refresh changed/advisory-sensitive
predicates; never infer current compliance from historical results.

For each significant security control state: objective, binding source, threat or
failure mode, candidate methods, verification criteria and residual risk. Any
replacement needs evidence of equal or stronger protection; if insufficient,
retain the original and defer the replacement for separate review.

## Finite investigation and blocker handling

Define each investigation's objective, evidence threshold and termination condition
before starting. Consult only named authorized relevant sources and direct source
references; do not repeat repository discovery, recover sessions or open a new
investigation merely because the current conversation lacks evidence.

Reuse a valid assessment/review. Repeat only for new material evidence, changed
requirements/implementation/risk, an identified material defect, invalid identity/
freshness, or an independently binding refresh. Do not repeatedly investigate the
same unresolved question with unchanged inputs.

Distinguish UNKNOWN (not established), FAIL (a criterion failed), BLOCKED (a named
next action cannot proceed), accepted risk and verified compliance. A time limit
may end inquiry, never convert an unresolved requirement into PASS.

Use one blocker-to-action record: affected claim/action, exact prerequisite and
source, observed condition, materiality/dependency, available evidence and limits,
smallest authorized resolution/decision, responsible authority and exit condition.
Escalate to that authority, retain mandatory blockers, and stop automatic retries.
An authorized risk decision must be documented, bounded and within the owner's
legitimate authority; it cannot invent history, certify an unknown control or
replace mandatory technical verification, legal duties or required independent
assurance. A policy exception requires its own applicable adoption process.

A blocker affects actions that depend on its control. Record that dependency:
SEC-003 can block dependency qualification, affected merges or release advancement;
unrelated synthetic testing, UI, documentation or local development may proceed
only under independent authority, without consuming blocked prerequisites or
claiming qualification. Preserve any independently binding broader stop.

## SEC-003 isolation clarification and preserved dispositions

The owner reports a bounded review that did not establish permanent physical
isolation as a binding Stage A requirement. This is a reconciliation input, not
an adopted amendment, verified assessment or permission to execute. Neither
persistently offline equipment nor temporary isolation with controlled release
is qualified by this proposal. Consider alternatives only against applicable
binding requirements and demonstrable risk; dedicated hardware is not mandatory
merely because it was previously recommended.

Confidential original files remain inaccessible without separate exact-file
access authority. Confidential-content transmission, including delayed transmission
after reconnection, remains prohibited without authorization. Local-persistence
risk acceptance does not authorize transmission. Where confidential state could
remain, reconnection needs a defensible release process under applicable policy;
reconnection is prohibited while confidential state remains uncontrolled.
Unknown handling risks cannot be resolved by owner preference alone. If a specific
binding isolation requirement applies, retain it pending a separately adopted
amendment. No Stage A feasibility assessment is authorized or reopened here.

**SEC-003 OPEN; Stage 1B NO-GO; R2 UNCHANGED; PR #451 HOLD; PR #452 HOLD.**
F-01-F-04 remain unresolved pending qualified disposition; G-02 historical
conflicting decisions remain unresolved; C07 remains an unresolved failing control.
No historical finding/review is closed, upgraded to PASS or waived. Complete R2,
all applicable specialized gates, original native/platform requirements, exhausted
allowances and historical limitations remain intact. Any SEC-003 criterion change
requires separate explicit owner review and prospective adoption.

## Scheduled and Autonomous Agents

Scheduled agents need explicit written instructions, authorized durable state
when required between runs, completed/skipped/failed records, and safe stops for
material assumption/authentication/permission/environment changes. Authority
progresses only as granted: read, analyze, propose, implement, validate, PR, merge,
release. Technical capability is not authorization.

## Conflict Rule

Apply the stricter applicable boundary and surface unresolved conflicts. Isolate
only genuinely independent authorized work; never use a general tier, this contract
or efficiency as a waiver. A material authority conflict blocks the affected claim.

## Updating This Contract

Adopt amendments through applicable repository review and explicit owner decisions.
Drafting is not adoption. Do not rewrite policy to accommodate agent preferences.
Recheck amendments against then-current adopted remote governance
before any adoption; no automatic transplant, supersession or publication.

## Specialized contracts and references

- [Detailed standards](STANDARDS.md), [security policy](../../SECURITY.md),
  [testing/privacy contract](../../TESTING.md), [workflow tooling](../CODEX_WORKFLOW.md).
- [Frozen persistence spec](../architecture/durable-persistence.md), SHA-256
  `A77DAF73978A74A9869A4B9558ECC49A96B4AE4AD183F9D646A18CB1B7E362B4`.
- [Recovery matrix](../DESKTOP_PACKAGE_IMPORT_RECOVERY_MATRIX.md),
  [recovery invariants](../DESKTOP_PACKAGE_IMPORT_RECOVERY_INVARIANTS.md),
  [traceability](../architecture/durable-persistence-traceability.md),
  [tool evaluation](../AI_TOOL_EVALUATION.md).
- SEC-003 technical sources absent from this historical baseline are referenced
  at the separately observed remote revision in the [proposal register](GOVERNANCE_SIMPLIFICATION_PROPOSAL.md#baseline-and-authority-register).
  Their absence grants no waiver; do not access referenced confidential originals.

## Preserved specialized records and interpretation

The following complete specialized tail is reproduced without textual change from
[verified remote CONTRACT.md](https://github.com/adamo-sys/coin-analyzer/blob/31a0b19e0bd714fc498a84783670951550d853dd/docs/agent-ops/CONTRACT.md),
starting at the first Package 0 amendment. Every adoption condition, exception
scope, historical limitation, mandatory review, accounting limit and operational
hold remains intact. Retaining proposed text does not adopt it. Historical
package-local statements such as "this package" and "unpublished" retain their
original snapshot scope; they describe neither this review nor current publication
status. No historical EDR gap is discharged by this governance review.

The earlier historical assurance text remains available at the
[authorized immutable baseline](https://github.com/adamo-sys/coin-analyzer/blob/0a4a4bc8f9ae4eed0b3981d8fd1d25d4f83073e0/docs/agent-ops/CONTRACT.md#sec-003-assurance-tier-amendment).
Its historical attribution is preserved; the remote adapted representation below
controls this proposal's current-source comparison. This is clause preservation,
not a new SEC-003 or Package 0 adoption, qualification or disposition decision.
Relative source links in the reproduced tail use the pinned remote repository
layout. Targets absent from this historical checkout remain pinned-source locators,
not permission to access protected originals or a claim of local availability.
General procedure adoption cannot adopt separately proposed specialized sections
by implication; each keeps its own required owner decisions and change control.

**Package 0 — single historical checkpoint acceptance amendment**

**1. Effect and authority**

This amendment is ineffective until explicitly approved by the owner and adopted through CONTRACT.md’s normal repository-review process. Draft preparation, the earlier append authorization, and the owner’s reported execution do not constitute adoption.

This is a narrowly scoped qualification of Core Principle 3 solely for the historical evidence requirements identified below. It changes the acceptance basis for one historical checkpoint append. It does not certify compliance with the original procedure, retroactively authorize an execution context, or relax operational safeguards for future work.

**2. Exact scope**

This amendment applies only to:

- Worktree: `C:\Users\adamo\.codex\worktrees\first-save-filesystem-phase1\coin-analyzer`
- Branch: `feature/first-save-filesystem-phase1`
- HEAD/base: `8a2258614ac774e4578d1b75046fe0bc0c6a3f11`
- Target: `docs/agent-ops/checkpoint-first-save-filesystem-phase1.md`
- Evidence root: `C:\CoinAnalyzerPhase1Temp\package0-checkpoint-20261017-01a14841`
- Reviewed `checkpoint-write-packet.md`, SHA-256 `FD921C4B24D39544DDB74067809C0D1B392148386DA3392E57A6570BB9E5040B`.

**3. Acceptance clauses being amended**

For acceptance of this historical event only, the alternative criteria below supersede the requirement to establish complete historical compliance with:

- Write-packet pre-write steps 3–4, lines 35–36: contemporaneous raw-index capture, index fingerprint, and historical safeguard checks.
- Pre-write step 5, line 50: complete writer receipt, including argv, timestamps, writer identity, approval reference, and measured hashes.
- Write/post-write requirements, lines 54 and 58: proof of the prescribed execution and paired preservation comparisons.
- Independent verification requirement, line 60: verification of the complete write receipt and actual authorized writer scope.
- The retained owner authorization of `2026-10-17T12:16:57.363Z`, execution requirements 2, 6, and 7 and its final requirement that every mandatory acceptance condition be satisfied, solely insofar as they require the missing historical proof.

These original requirements and their unmet status remain preserved. No historical packet, approval, receipt, or review verdict shall be rewritten.

**4. Permanent historical evidence limitations**

The acceptance record shall permanently state **UNAVAILABLE HISTORICAL EVIDENCE — ORIGINAL REQUIREMENT NOT SATISFIED** for:

1. A complete actual writer execution receipt.
2. A contemporaneous pre-write raw-index identity, size, and hash capture.
3. A paired writer pre-write/post-write raw-index comparison.
4. Independent corroboration of the actual sanctioned, ordinary non-elevated writer context.
5. Proof that every required safeguard executed successfully.

“Unavailable” describes the authorized retained record; it is not proof that no record exists anywhere. Neither this amendment nor new observations may be presented as supplying those historical observations.

**5. Alternative acceptance criteria**

Acceptance under this amendment requires one bounded independent verification confirming:

a. The exact identity above and preservation of the scoped repository state against retained evidence.

b. The following checkpoint relationship, using raw bytes:

- Retained rollback image: 104,367 bytes; SHA-256 `D84CFCA591D31CAF634D1E5BE5B5B17D423D37B86C25EE7C22DB2455C7F7C8D1`.
- Reviewed payload: 8,455 bytes; SHA-256 `9189D54981A099D134A433BC3392CB31EEA4614271DCC0A5FDB8C6949444D568`.
- Resulting checkpoint: 112,822 bytes; SHA-256 `03DC6D882818D819DEF9966F816ABF28C0F8E9B8A1F59FAAB33AD34F876A76AD`.
- The checkpoint equals the entire retained rollback image followed by exactly the reviewed payload, without additional or changed bytes.

c. Integrity and accurate characterization of the retained approval, owner execution report, command-history excerpt, rollback image, and independent post-write findings.

d. Current semantic index emptiness and current raw-index/protected-file comparisons against the retained observations. These establish current consistency only; they shall not be described as historical pre-write preservation.

e. Continued applicability of the other Package 0 requirements and retained dispositions, without repeating selector, cleanup, or checkpoint-chain investigations. The historical `5EB442…4347B` assertion remains UNVERIFIED and NON-AUTHORITATIVE.

f. Explicit owner acceptance of the residual uncertainty in section 6.

**6. Accepted uncertainty**

Matching resulting bytes do not establish the actual writer process, execution context, complete command sequence, or execution of every safeguard. They cannot exclude transient index changes later restored, an unrecorded failed attempt, another execution context, or omitted checks. These are unresolved possibilities, not findings that such events occurred.

**7. Independent review and finite exit**

The reviewer must be separate from the writer and amendment preparer, remain read-only, and assess the exact approved amendment, its governing authority, named retained evidence, current scoped state, and alternative criteria.

The review shall return PASS, PASS WITH NOTES containing only non-blocking findings, or FAIL. It shall identify the reviewer, exact snapshot, findings, evidence, and limitations. The original FAIL-for-closure verdict remains intact.

The owner shall explicitly approve or reject this amendment, including whether approval conditionally authorizes the disposition “Package 0 ACCEPTED UNDER AMENDED CRITERIA — PERMANENT HISTORICAL EVIDENCE GAPS.”

Rejection ends this proposal with Package 0 BLOCKED. Approval permits only the agreed bounded verification after valid adoption. Missing authority, a discrepancy, denied access, or a blocking finding ends verification with Package 0 BLOCKED. No automatic recovery or re-review campaign follows.

Only valid adoption, explicit conditional disposition authority, satisfaction of all alternative and unchanged requirements, and the required independent verdict permit that labelled disposition. It shall never be shortened to a claim that the original historical requirements were satisfied.

**8. Exclusions**

This amendment authorizes no checkpoint append, rollback, index/repository mutation, permission change, test, CI action, commit, publication, Package 1 work, or Phase 2 work. Any separately required adoption action needs its own authority.

Phase 1 remains NO-GO and Phase 2 HOLD until their applicable gates are independently satisfied and the required owner authorization is given.

**Package 0 — prospective exception for one known governance-file preservation discrepancy**

**1. Effect, authority, and limited purpose**

This supplemental amendment is ineffective until explicitly approved by the
owner and adopted through CONTRACT.md’s normal repository-review process.
Preparation, implementation, publication, or the presence of amendment text in
the protected checkout does not establish adoption or Package 0 acceptance.

This is an additional, narrowly scoped qualification of Core Principle 3 and
of the preceding “Package 0 — single historical checkpoint acceptance
amendment.” It permits prospective consideration of acceptance despite the
single governance-file preservation discrepancy identified below. It does
not establish compliance with the original preservation requirements,
retrospective propagation authorization, or permission for any further
protected-checkout change.

The checkpoint packet’s independent restrictions require the additional
explicit owner decision in section 4. Upstream adoption alone does not
satisfy that requirement.

**2. Exact protected scope and attributed fingerprints**

This exception applies only to:

- Repository: adamo-sys/coin-analyzer.
- Protected worktree:
  C:\Users\adamo\.codex\worktrees\first-save-filesystem-phase1\coin-analyzer
- Protected branch: feature/first-save-filesystem-phase1.
- Protected HEAD/base: 8a2258614ac774e4578d1b75046fe0bc0c6a3f11.
- Governance file: docs/agent-ops/CONTRACT.md.
- Historical checkpoint target:
  docs/agent-ops/checkpoint-first-save-filesystem-phase1.md.
- Retained checkpoint packet:
  C:\CoinAnalyzerPhase1Temp\package0-checkpoint-20261017-01a14841\checkpoint-write-packet.md
- Packet SHA-256:
  FD921C4B24D39544DDB74067809C0D1B392148386DA3392E57A6570BB9E5040B.

The owner supplied these raw-byte fingerprints:

- Historical protected CONTRACT.md: 5,923 bytes; SHA-256
  D0CCA7E9C77A8B4D72B2E8375B3409A0AE6E4969BE5D3657CBFDD8B5C7AE3A07.
- Current retained protected CONTRACT.md: 12,602 bytes; SHA-256
  CE2F03D374585FDAFFBF0A80BC9CDEECBC3001E44DC9E13C60863E6C25F8141C.
- Upstream CONTRACT.md merged through PR #415 at commit
  f76a22405c4e0f4c77a1d3576e02ecec8ec7af86: SHA-256
  5832001C38C06C1835B388A05E87D5EBE7EC53804CB8A5331146AC69E8A8D71A.

The owner reports that the original 5,923-byte prefix remains intact, that
the current protected file contains the appended amendment, and that removing
146 CR bytes in memory produces the 12,456-byte merged amendment version.

These are attributed findings until independently verified within separately
authorized scope. Content correspondence does not establish raw-byte
preservation or historical propagation authorization. No normalization,
replacement, or restoration of the protected file is authorized.

The current fingerprint identifies the exact retained discrepancy. It does
not replace the historical fingerprint or become evidence that the original
preservation requirement was satisfied.

**3. Permanent disclosure and exact acceptance qualification**

Every acceptance record relying on this exception shall permanently include:

KNOWN GOVERNANCE PRESERVATION DISCREPANCY — ORIGINAL REQUIREMENT NOT SATISFIED; HISTORICAL PROPAGATION AUTHORIZATION UNVERIFIED.

The historical and current raw-byte fingerprints differ. Original
CONTRACT.md preservation was not satisfied. Retention of the current bytes
does not authorize their historical propagation or establish who propagated
them, when, or under what authority.

For this exact discrepancy only, this supplement qualifies the prospective
acceptance application of:

- The preceding amendment’s section 1 limitation to the previously enumerated
  historical evidence requirements and section 3 enumeration of those
  requirements.
- Its section 5(a) scoped-state preservation requirement, section 5(d)
  protected-file comparisons, and section 5(e) continued Package 0
  requirements.
- Its section 7 discrepancy-stop consequence, independent verification,
  owner acceptance, and labelled disposition requirements.
- The checkpoint packet’s line 29 sole-change restriction; line 36 unchanged
  governance hashes; line 58 governance-hash equality and checkpoint-only
  difference; line 60 preservation verification; and lines 64–66 discrepancy
  stop consequences, solely as acceptance barriers arising from this one
  identified CONTRACT.md difference.

This qualification changes only whether future acceptance may proceed under
express amended criteria. It does not alter the original writer scope,
convert the governance change into an authorized historical operation, or
erase any original violation, stop condition, or review finding.

Every other acceptance requirement remains applicable, including the
preceding amendment’s exact checkpoint byte relationship, retained evidence
integrity, index requirements, all other protected-file and governance-file
comparisons, independence requirements, and permanent historical evidence
limitations. No unrelated discrepancy is excused.

**4. Independent checkpoint-packet restriction**

The retained packet is a separate governing constraint. This CONTRACT.md
amendment shall not be treated as automatically overriding it.

Before this exception may be used, the owner must separately and explicitly
approve a prospective qualification of the acceptance consequences of the
packet provisions identified in section 3, limited to the exact historical
and current CONTRACT.md fingerprints in section 2.

That decision must identify the packet by path and SHA-256, identify the
adopted upstream revision containing this supplement, and expressly
acknowledge both that original preservation was not satisfied and that
historical propagation authorization remains unverified.

The decision must be retained in a separately authorized adoption or
acceptance record outside the protected checkout and original evidence
artifacts. The packet itself, historical approvals, receipts, fingerprints,
and review verdicts shall remain unchanged.

Approval to prepare or implement this supplement does not constitute that
packet decision. Without the explicit packet decision, Package 0 remains
BLOCKED.

**5. Upstream application without protected-checkout mutation**

The adopted upstream contract may govern a later, separately authorized
Package 0 assessment by explicit owner designation of its exact adopted
revision and applicability to the protected identity in section 2.

That designation applies governing criteria to the retained snapshot. It
does not require or authorize checkout, cherry-pick, pull, copying,
normalization, or any other propagation into the protected checkout.

The protected CONTRACT.md shall retain the current raw bytes identified in
section 2. The assessment must cite the adopted upstream revision and the
owner’s applicability and packet decisions separately from the protected
file’s fingerprint. Local presence of amendment text is not proof of valid
adoption.

**6. Independent verification and owner acceptance prerequisites**

Before any acceptance under this exception:

1. A read-only reviewer separate from the historical checkpoint writer and
   amendment preparer must verify the exact adopted amendment, its authority,
   the explicit packet qualification, and the owner’s applicability decision.

2. Within separately authorized access, the reviewer must independently check
   the protected identity, exact current raw-byte fingerprint, and reported
   prefix and content correspondence. New observations must be dated and
   distinguished from historical evidence. In-memory comparisons do not
   authorize on-disk normalization.

3. The reviewer must assess every alternative and unchanged requirement of
   the preceding amendment. This supplement supplies no missing historical
   writer receipt, index capture, safeguard proof, or propagation authority.
   The original FAIL-for-closure verdict and the historical
   5EB442…4347B assertion’s UNVERIFIED and NON-AUTHORITATIVE status remain
   intact.

4. The reviewer must return PASS, PASS WITH NOTES containing only
   non-blocking findings, or FAIL, identifying the reviewer, exact reviewed
   revisions and snapshot, evidence, findings, and limitations. Requested or
   pending review does not satisfy this gate.

5. The owner must explicitly accept the residual historical uncertainty and
   this known governance preservation discrepancy, and separately authorize
   any resulting acceptance disposition.

If eventually authorized and supported by all required evidence, the
preceding amendment’s disposition label shall be extended to:

Package 0 ACCEPTED UNDER AMENDED CRITERIA — PERMANENT HISTORICAL EVIDENCE GAPS — KNOWN GOVERNANCE PRESERVATION DISCREPANCY.

That label must accompany the permanent disclosure in section 3. It shall
never be shortened into a claim of original compliance or historical
propagation authorization.

Missing authority, denied access, a different fingerprint, any additional
discrepancy, or a blocking finding leaves Package 0 BLOCKED. The preceding
amendment’s finite-exit rule remains applicable; no automatic repair,
restoration, investigation expansion, or re-review campaign is authorized.

**7. Exclusions and retained status**

This supplement grants no filesystem or repository mutation, checkpoint
append, restoration, index change, permission change, test, CI execution,
branch creation, commit, push, PR, merge, publication, Package 1 work, or
phase advancement authority. Each separately required implementation,
adoption, verification, recording, or publication action needs its own
applicable authorization.

Proposal, implementation, adoption, and review do not themselves certify
acceptance or grant execution permission.

Until separately authorized acceptance and phase decisions satisfy their
applicable requirements:

- Package 0: BLOCKED.
- Phase 1: NO-GO.
- Phase 2: HOLD.
- Execution allowlist: EMPTY.

## SEC-003 Assurance-Tier Amendment

### Authority, applicability and incorporated R2

The owner previously approved the three-tier architecture reviewed under
`SEC003-EDR-DOC-20261027-01` for controlled governance adoption, subject to
the two nonblocking review notes below. The owner separately authorized
preparation of this one adapted target-main integration draft. Preparation
does not establish target-main adoption or approval of the integrated diff.
The prerequisite changes below become applicable on this target only after
explicit owner approval and normal repository-review adoption.

This section grants no execution, acquisition, installation, CI, dependency-change,
spending, branch/worktree creation, commit, push, PR, merge, publication,
independent review or follow-up authority. The current drafting package's
branch/worktree and sole-file editing authority comes only from its bounded
owner authorization. Independent review of this integrated diff remains pending.

Repository: `adamo-sys/coin-analyzer`.
Target-main HEAD/base: `7374c234a5e985d654cc9a87dda32dc7e88e8dbf`.
Draft branch: `docs/sec-003-target-main-integration`; isolated worktree:
`C:/Projects/coin-analyzer/build/worktrees/sec-003-target-main-integration`.
The entire pre-amendment target contract is retained as an unchanged LF prefix:
22,435 bytes, SHA-256
`483E76F88B293437C1F9BAC2F114275CBFCE727EA9CEBBECC6269961B76FFCEB`.

The substantive source is the amendment at commit
`2f2fc58c59cef8df8ba63b671facc049e6161932`, whose complete committed LF
CONTRACT.md blob is 30,155 bytes, SHA-256
`F8F7B6CC26A4B825A55CF414EA2E078B8023874FF0B6507E00AFC25940B24845`.
Its historical implementation baseline was branch
`docs/deferred-mass-research-candidate`, HEAD/base
`cb54d10dd19b2c023c1f73344234358df5d802b7`; its pre-amendment contract
was 5,923 bytes, SHA-256
`D0CCA7E9C77A8B4D72B2E8375B3409A0AE6E4969BE5D3657CBFDD8B5C7AE3A07`.
Those historical identities are not the target-main baseline.

The operating contract, [runbook](RUNBOOK.md), [standards](STANDARDS.md),
[AGENTS.md](../../AGENTS.md) and [testing/privacy contract](../../TESTING.md)
continue to apply. Upon valid target-main adoption, only the expressly identified
SEC-003 sequencing/applicability provisions below are superseded for separately
authorized lower-tier work. All other protected boundaries and authority
restrictions remain controlling.

Both preceding Package 0 amendments remain unchanged: "single historical
checkpoint acceptance amendment" and "prospective exception for one known
governance-file preservation discrepancy." Their narrowly scoped qualifications
of Core Principle 3 and historical acceptance requirements, exact identities,
permanent disclosures, independent packet decision, upstream applicability
designation, protected-checkout non-mutation, independent verification, owner
acceptance and finite-exit requirements remain intact. SEC-003 prerequisite
supersession neither overrides those requirements nor broadens, revokes or
repurposes their scoped exceptions. This draft supplies no Package 0 adoption,
packet qualification, applicability designation or acceptance decision.
Package 0 BLOCKED, Phase 1 NO-GO, Phase 2 HOLD and execution allowlist EMPTY
remain as stated in the preceding supplement until their own gates and separate
owner decisions are satisfied. No protected Package 0 material is changed.

Retained SEC-003 sources are under the original checkout root
`C:/Projects/coin-analyzer`, at
`build/worktrees/sec-003-1-reconciliation`, recorded base
`1e4150df50815ba2f501a8d12d15acf6dd9abee4`:

- `docs/security/SEC-003_DEPENDENCY_CONTRACT.md`;
- `.sec003-1-local/authorization.txt`;
- `.sec003-1-local/ci-qualification-design-01.md`;
- `.sec003-1-local/owner-decision-record-01.md`;
- `.sec003-1-local/contracts/SEC0031_R2_APPROVED.txt` and its preservation manifest.

The complete **SEC-003.1 R2 — Integrated prospective security contract** is
incorporated by exact identity: **39,704 bytes**, SHA-256
`4B0FF509AAA0AC511BA1905BAFAF38306AB7B5934E1FD8289E944AD069CF2778`.
Its complete normative C1–C12 text, all mandatory prose and all 30 C12 cases
control Tier 3 and every operation within R2's original applicability.
The summaries and lower-tier mapping below neither replace nor modify that text.
Missing or mismatched retained R2 bytes block reliance on this incorporation;
no reconstructed or summarized substitute is permitted. Byte correspondence
does not create new provenance or approval; those remain attributed to the
retained record and manifest.

The retained LPAC parking checkpoint under that same original checkout root at
`build/worktrees/sec-003-lpac-feasibility/docs/security/SEC-003_LPAC_PARKED.md`
remains **UNVERIFIED / PARKED**. Profile creation and Job Object configuration
did not demonstrate worker isolation.

### Assurance tiers

| Tier | Permitted assurance claim | Required boundary |
|---|---|---|
| **1 — Ordinary development CI and dependency integrity** | A named profile/target has a reproducible, complete, consistently installed and audited dependency set, with bounded synthetic behavior evidence | Approved CI platform and toolchain are trusted infrastructure. No claim of containing deliberately hostile dependency execution |
| **2 — Isolated untrusted dependency execution** | A named operation ran within independently demonstrated restrictions on files, credentials, network, resources, descendants, and evidence production | A separately reviewed and adopted platform-specific containment contract |
| **3 — R2 high-assurance runtime qualification** | Only the result permitted by the complete original R2 contract | R2 C1–C12, all 30 C12 cases, actual platform qualification, and separate owner authority |

Classification follows the operation and threat model, not convenience. A suspicious artifact or deliberate hostile-execution experiment cannot be assigned Tier 1 merely because it runs in CI. Tier 2 does not automatically qualify an R2-governed operation.

### Explicit prerequisite amendment and limits

The source amendment identified the following SEC-003 provisions for supersession.
Upon valid target-main adoption, only these limited sequencing/applicability
changes apply. They do not supersede unrelated governance or either Package 0
amendment and its scoped exceptions. Historical authorizations are not revived
and no lower-tier operation is admitted without a new exact, bounded owner
authorization.

| Prior prerequisite provision | Tier 1 change | Tier 2 change and retained limit |
|---|---|---|
| Full R2 qualification treated as a prerequisite to dependency work following the blocked Windows/WSL extraction route; retained CI design section 5 step 3 and owner decision record section 10 P5 require R2 or an explicitly adopted distinct procedure | Full R2 is not a universal prerequisite for ordinary trusted development dependency assurance under a separately approved Tier 1 provisioning/install contract | A distinct, independently reviewed and adopted platform containment contract may govern a distinct operation. R2 still applies in full to the original Windows-supervised WSL extraction; relabeling that operation cannot waive it |
| Retained SEC-003-1 authorization's acceptance gates require the approved native matrix; owner decision record section 10 requires all eight universal outputs before later application solving | A separately authorized single profile/target pilot may produce limited Tier 1 evidence before the full native matrix and all eight outputs are complete | A separately authorized contained operation may produce only its scoped Tier 2 evidence before global qualification; it cannot accept shared locks, migrate consumers or credit absent lanes |
| Existing Windows/WSL provisioning and recovery route as the available route to interpreter/tool preflight | Ordinary Linux provisioning requires its own approved acquisition/install contract, exact artifact and trust assumptions | A distinct Linux containment/provisioning route requires its own adopted contract and native qualification; failed Windows/WSL extraction or exhausted allowances supply no authority |

These are changes to sequencing and applicability, not dependency-closure,
tool-qualification, audit, privacy, budget or acceptance waivers. The existing
requirement to qualify complete interpreter/bootstrap/resolver/scanner closures
before application solving remains. All eight outputs and the full approved native
matrix remain prerequisites to global SEC-003-1 acceptance and later consumer
migration; SEC-003-2/3 prerequisite ordering is unchanged. Limited lower-tier
evidence cannot satisfy them by implication.

No support promise is narrowed. Historical attempts and partial extraction trees
remain unqualified. R2's archive invariants, filtering/link policy,
descriptor-relative writes, preservation and prohibition on extracted
interpreter/module execution remain controlling wherever R2 applies.
If an operation straddles tiers or its applicability cannot be resolved, stop
before execution for the smallest explicit owner decision; use no implied waiver.

### Control-by-control requirements matrix

The Tier 3 column summarizes applicability; **the complete original R2 text controls without deletion or substitution**.

| R2 control | Tier 1 requirement | Tier 2 additional requirement | Tier 3 |
|---|---|---|---|
| **C1 — Scope and trust** | Declare platform, runner, actions, toolchain, publisher and advisory-service trust; exclude privileged-compromise resistance | Identify and qualify the enforcement boundary against the stated untrusted workload | Full original Windows/WSL TCB, exclusions and protected boundaries |
| **C2 — Admission/accounting** | Bind authorization, inputs, identities, counters and finite allocation before work; no budget reset | Charge setup, execution, containment and evidence work to the operation’s approved interval | First admitted QPC sample; integer `D=T0+420×frequency`; original accounting and observer-tail exception |
| **C3 — Supervision** | Separate application and audit environments; distinguish producer assertions from independent verification | Enforced workload/control/verifier separation, creation-bound identities, descendant and resource accounting; same-user processes alone insufficient | Complete S/W/C/E architecture, principals, ACLs, jobs, handles and qualified IO registry |
| **C4 — Timing** | Finite stage limits; late, cancelled or incomplete lanes cannot pass; no hard cessation claim | Independent deadline observation and demonstrated containment/cancellation behavior with recorded latency | Original 300/330/390/405/420-second limits and strict pre-D completion |
| **C5 — Isolation/termination** | Disposable approved runner; no access to private material or unrelated workloads | Demonstrate filesystem, credential, egress, process and restart restrictions; exact target-specific termination authority | Exclusive registered WSL target, retained lease/ownership rules and target-only control |
| **C6 — States** | Report generation, installation, closure, audit, behavior and evidence states separately | Also distinguish request, process exit, descendant cessation, IO completion and containment state | Complete orthogonal state model; no inferred transitions |
| **C7 — Failure** | Missing, unknown, failed, cancelled or unapproved-skipped required evidence prevents acceptance | Irreversible attempt rejection; cleanup cannot upgrade it | Original cumulative rejection lattice and no same-attempt rescue |
| **C8 — Completion** | Independent review of complete retained evidence; job exit alone insufficient | Trusted completion evidence outside workload control, including required cessation and IO closure | Original publish/acknowledge/helper-exit/final-QPC sequence and S-only attestation tail |
| **C9 — Evidence** | Exact input/output identities, inventories, commands, exits, raw diagnostics and audit coverage; disclose storage limits | Bounded strict schemas, replay/spoof rejection and protected verifier-owned evidence | Complete original ledger, capture, namespace, publication and attestation protocol |
| **C10 — Races/preservation** | Immutable scoped inputs, reviewed artifact identities, sterile configuration and preserved failures | Demonstrated object/ancestor identity protection and resistance to workload namespace substitution | All original handle, filesystem, archive, topology, link and preservation requirements |
| **C11 — Lifecycle** | Review applicable tooling; preserve primary and cleanup failures; no silent repair | Demonstrate partial-start, drain, flush, independent-close and pending-IO handling | Original remediation obligations, fresh source identities, independent review and runtime qualification |
| **C12 — Qualification** | Finite clean and negative controls for dependency integrity | Synthetic controls plus actual native containment tests; simulation alone insufficient | All 30 original cases plus actual platform qualification |

R2’s exact archive invariants, filtering/link policy, descriptor-relative writes, preservation rules and prohibition on extracted interpreter/module execution remain intact wherever that operation applies.

### Acceptance labels, failures and promotion

Every result must identify the tier, exact profile/target, input revision, toolchain, evidence snapshot and coverage. Labels:

| Label | Meaning |
|---|---|
| `PROPOSED / NOT RUN` | Design only |
| `BLOCKED` | Required authority, environment, budget or qualification unavailable |
| `REJECTED` | An admitted attempt violated a requirement or produced incomplete evidence |
| `T1 — ACCEPTABLE FOR OWNER REVIEW` | All declared Tier 1 predicates passed for that lane |
| `T2 — ACCEPTABLE FOR OWNER REVIEW` | Tier 1 predicates and the adopted containment contract passed for that operation |
| R2 `ACCEPTABLE_FOR_OWNER_REVIEW` | Only the original R2 eligibility result, with its observer-tail exclusion disclosed |

No label means “secure,” “SEC-003 closed,” or “Stage 1B approved.”

Acceptance requires complete applicable evidence, zero unapproved vulnerability findings or coverage gaps, and independent review without unresolved blockers. Missing advisory responses, unsupported packages, malformed reports, unexplained inventory differences and absent required lanes prevent acceptance.

Promotion requires a **new explicit authorization**, applicable stronger controls, independent final-snapshot review and native evidence. Tier 1 evidence can be reused only where its identities and predicates remain applicable; it cannot substitute for containment. Tier 2 evidence cannot substitute for any R2 requirement.

### Tier 1 pilot specification — HOLD / NOT AUTHORIZED

**Purpose:** demonstrate complete dependency accounting for one existing profile and target. It would not amend shared files or migrate consumers.

**Selected profile and target:** Core on Ubuntu 24.04 x86-64, conventional-GIL CPython 3.12.15, using the retained approved `20261021` non-stripped `install_only` build.

**Input reference:** the retained reconciliation Core profile at `1e4150df50815ba2f501a8d12d15acf6dd9abee4`. This selection must appear explicitly in any future pilot authorization. The pinned target-main checkout is a different baseline; their manifests must not be mixed.

The historical failed extraction and partial tree are excluded. Clean provisioning needs an adopted, reviewed Tier 1 Linux installation contract for the exact approved artifact. If unavailable, the pilot remains **BLOCKED**; no substitute build or repair route is selected here.

Required pilot evidence:

1. **Complete dependency closure.** Resolve every recursive direct requirement, extra, marker and transitive metadata edge. Retain approved candidate intent, including pandas 3.0.6, Flask 3.1.3 within `<4` and qrcode `[pil]` 8.2. **Pillow 12.3.0 is UNQUALIFIED pending independent security/advisory reassessment**; the historical retention preference is not qualification or permission to accept it into a qualified dependency set. That reassessment requires separate authorization and must precede acceptance. Preserve compatible reviewed pins; justify every delta. This amendment supplies no invented transitive versions.
2. **Set equality.** For this target, prove `L = I = A`: evaluated locked distributions, fresh installed distributions and distributions actually submitted for audit. Validate metadata edges separately; an inventory alone does not prove closure.
3. **Tool accounting.** Qualify the retained uv 0.13.5, pip 26.2.2 and pip-audit 2.10.1 selections and their complete bootstrap/tool closures. No open-ended bootstrap exemption or scanner installed into the application environment.
4. **Reproducibility.** Independently generate first/second candidates from the same explicit seed and configuration, then replay the accepted output. Compare canonical locks, allowing line-ending normalization only. Reinstall into a second clean application environment from the approved wheel set with dependency fetching disabled; require inventory equality and `pip check`.
5. **Independent audit coverage.** Audit the complete evaluated application set from the separate scanner environment. Independently verify requested versus returned package/version sets and collection status. Record scanner identity, advisory service, timestamp, exceptions and input digest. A scanner’s zero report cannot establish its own trust or closure completeness.
6. **Synthetic behavior.** Cover core imports, Excel round-trip, image processing, Flask request handling, QR generation and optional OCR/AI absence using synthetic fixtures and temporary paths. No provider calls. No GUI/OCR qualification credited.
7. **Artifact integrity.** Record origins, sizes and hashes of consumed interpreter/tool/wheel artifacts. Hashes establish correspondence, not publisher honesty or absence of malicious code. No SBOM or offline-replay claim without separate evidence.

The finite negative-control manifest must reject each of these independently:

- Missing Flask/qrcode direct coverage.
- Missing transitive edge or incorrect extra/platform marker.
- Manifest/lock version conflict.
- Unexpected installed package.
- Changed or unapproved artifact/source.
- Skipped package, partial audit, malformed response or advisory outage.
- Failed, cancelled or missing required sub-result.
- Stale, altered or producer-forged evidence.

Include one clean control. Preserve expected versus observed outcomes. Do not install malicious samples to test these bookkeeping failures.

**Proposed pilot ceilings:** six disposable application/tool environments; nine total first/second/replay generations across the application and two tool profiles; 180 seconds per generation; 600 seconds for the application lane; **1,800 cumulative machine-seconds**, including preparation, verification, concurrency and a 180-second failure-handling reserve. Every subordinate limit remains capped by the available total.

These are proposed maxima, **not available allowance**. They require reconciled headroom under the historical ceilings. First material failure ends the pilot; no automatic correction, alternate platform, retry or investigation cycle follows.

### Priority CI/audit consistency findings

These priority remediation candidates preserve the source amendment's static
consistency findings. The target-specific pandas/Flask facts below are based on
the pinned target-main manifests and locks, not a dependency execution or audit.
Runtime consequences and exploitability remain `needs_validation`.
This amendment authorizes no investigation or correction:


| Finding | Confirmed static evidence | Still requiring validation |
|---|---|---|
| Different installation and audit inputs | [Tests](../../.github/workflows/tests.yml) installs `.txt` manifests; [Dependency Audit](../../.github/workflows/dependency-audit.yml) audits three `.lock` files | Actual selected/installed/audited set equality for a particular run |
| Flask/qrcode omissions | Both are declared in [core requirements](../../requirements.txt); neither appears in the three inspected locks | Complete target-specific closure and actual audit coverage/impact |
| Target-main pandas mismatch | At pinned target main, core requires pandas `3.0.6`; runtime, development and AI locks pin `3.0.5` | Complete target-specific closure and actual installation/audit consequences |
| AI floor mismatch | AI manifest requires OpenAI `>=3.13.0`; AI lock pins `3.8.0` | Current runtime/audit consequences |
| Incomplete independent reporting | Audit steps are sequential; a preceding failure can prevent later steps. Workflow does not request strict collection or prove closure | Selected scanner behavior and retained results under failures |
| Broader consumer drift | The source amendment's inspected advisory workflows add tools after manifest installation, including unpinned hypothesis | Current target-specific consumer inventories and audit coverage; no refreshed broad consumer assessment is claimed |

These are **consistency findings**, not confirmed exploitability findings or approved remediation decisions.

Baseline distinction matters: the source amendment's historical assessment core
declared pandas **3.0.5** and Flask `>=3.1,<4`; its warning against asserting
the historical pandas mismatch described that source baseline only. The retained
reconciliation profile declares pandas **3.0.6** and Flask `>=3.1.3,<4`.
At pinned target main `7374c234a5e985d654cc9a87dda32dc7e88e8dbf`, core
also declares pandas **3.0.6** and Flask `>=3.1.3,<4`; the three inspected
locks still pin pandas **3.0.5** and omit Flask/qrcode. The pandas manifest/lock
mismatch therefore applies to this target. Neither those matching direct
requirements nor this static comparison establishes complete dependency closure,
installation consistency, advisory coverage or qualification.

### Trust assumptions, residual risks and outstanding Windows evidence

Tier 1 would trust the approved CI provider, runner image, privileged platform services, approved toolchain and package publishers. Ordinary approved package installation/import may execute third-party code. Dependency auditing and hashes do not contain malicious publishers or detect every vulnerability.

Tier 2 must demonstrate its claimed restrictions on the actual platform. A container label, virtual environment, timeout, process group or second process does not establish that boundary.

Across tiers:

- Same-platform producer/verifier separation cannot defeat privileged platform compromise.
- A hosted runner label is not an immutable image identity.
- Version reproducibility does not freeze advisory databases.
- Flush/upload success does not prove physical durability.
- Artifact withdrawal can prevent replay without authorized retention.
- Public sources and TLS do not eliminate publisher or index compromise.
- Source export, console output, artifact retention and credentials require separate scoped controls.
- Protected records, photos, exports and local-only JPEGs remain excluded.

The retained **Windows 11 24H2 x64** requirement remains mandatory and unqualified: all three approved Windows interpreter builds, eight profiles, applicable GUI/AI-floor aliases, complete closure/audits/replay, and native synthetic feature evidence. Windows 10 host observations, hosted Windows 2025, Ubuntu and WSL do not substitute.

R2 additionally needs actual Windows/WSL principal and ACL separation, credential mapping/interop controls, process/job/handle accounting, QPC continuity, exclusive registered-distro lease, qualified IO completion and publication semantics, all 30 C12 cases, and complete finalization/attestation evidence.

Historical preflight/recovery allowances remain exhausted or non-reusable. The retained record reports **5,046.4083199 seconds plus subsequent unmetered work**; this is not a current total or spendable remainder. The 36,000-machine-second ceiling and existing counters remain unchanged. No current headroom is certified.

### Independent design review, mandatory notes and remaining decisions

Independent reviewer `/root/sec003_assurance_edr` returned **PASS WITH NOTES**
with no blocking findings for fixed logical snapshot
`SEC003-EDR-DOC-20261027-01`: the complete proposed amendment, controlling
owner dispositions, review/funding authorization and fixed source
manifest/selections. No whole-packet cryptographic digest is claimed.
All 38 named source fingerprints matched at entry, reviewer exit and the
preceding package's final preservation check.

Coverage comprised all eight review questions: full Tier 3 preservation and
native Windows requirements; explicit prerequisite changes; tier boundaries;
pilot closure/audits/reproducibility/negative controls; pilot accounting;
Flask/qrcode/OpenAI findings; Pillow qualification status; and fail-closed
labels/promotion. This design review did not execute or qualify any platform,
dependency set, advisory reassessment or pilot.

Both nonblocking notes remain mandatory:

1. **Pillow wording:** Every standalone amendment must explicitly retain
   **Pillow 12.3.0: UNQUALIFIED pending independent security/advisory reassessment**.
   The historical candidate/retention preference cannot accept that version.
2. **Pilot scheduling:** Nine generations at their 180-second maxima plus the
   180-second reserve consume all proposed 1,800 seconds. Preparation and
   verification require shorter actual durations or a separately approved
   allocation. The maxima establish neither feasible scheduling nor headroom.
   The pilot remains **HOLD** pending reconciled budget, feasible scheduling
   including preparation/verification/reserve, and separate execution authority.

The single design review used separate documentation-review allocation
`SEC003-DOC-EDR-20261027-01`; it is completed and supplies no further review
or runtime allowance. HIGH reasoning was requested; independent setting
telemetry and enforceable total-token limits were unavailable. Reported wall
intervals were 138 seconds for the reviewer and 376 seconds from preparation
through preservation verification; these are not CPU/cumulative machine-time
measurements. Estimated input exceeded its target; exact input, reasoning and
total-token consumption were unavailable. Unused allowance cannot transfer to
runtime execution.

**Review statuses are distinct.** The design **PASS WITH NOTES** above applies
only to `SEC003-EDR-DOC-20261027-01`. The last authenticated historical
original-final-diff EDR status is **NOT PERFORMED**, recorded in
`docs/agent-ops/CONTRACT.md` at source commit
`2f2fc58c59cef8df8ba63b671facc049e6161932`. A bounded read-only local
evidence reconciliation on 2026-10-28 did not authenticate a later
original-final-diff reviewer, verdict or retained review record. The owner
handoff's independent-source-review attribution remains unsupported and does
not supersede that status. This is an unresolved evidence gap, not proof
that no later review exists. The source's committed status supplies no
independent-review evidence. No original-final-diff review is credited to
this adapted integrated diff.

**Independent integrated-diff EDR: NOT PERFORMED / NOT AUTHORIZED in this
package.** No additional review resources are established for this integrated
file diff. This target-main draft remains uncommitted and unpublished pending
separately authorized integrated-diff review and owner disposition. Neither
prior design review nor unverified source-review attribution satisfies that gate.
No automatic review retry, investigation or correction cycle is authorized.

Remaining owner decisions are separate bounded authorization/resources for
integrated-diff review and any subsequent adoption/publication action; independent
Pillow reassessment; conservative runtime-budget reconciliation and feasible pilot
schedule; exact Tier 1 provisioning/install authority; and, only thereafter,
a separately authorized pilot. Tier 2 requires its own adopted containment
contract and native evidence. Native Windows and R2 qualification remain
outstanding. None of these actions begins automatically.

**Preserved status: SEC-003 OPEN; Stage 1B NO-GO; R2 UNCHANGED;
Windows protected-runtime recovery BLOCKED/PARKED;
Tier 1 pilot HOLD / NOT AUTHORIZED.**

## SEC-003 Tier 1 Linux provisioning: prospective adoption record

### Owner disposition and exact prospective scope

The owner's 2026-10-28 "Owner Authorization — SEC003-T1 Adoption
Documentation" records **SEC003-T1-LINUX-PROVISIONING-DRAFT-01: ADOPTED**
as a prospective governing contract. This record identifies the accepted
preserved representation below and carries forward its complete Sections 1–12,
subject to the narrow Section 8 disposition below. It does not authenticate
historical original bytes or convert documentation adoption into execution
permission. This documentation package remains uncommitted and unpublished;
publication requires a separate owner decision after final-diff review.

The authorized documentation baseline is branch `docs/sec003-t1-adoption`,
worktree `C:/Projects/coin-analyzer/build/worktrees/sec003-t1-adoption-docs`,
HEAD `9ebb14973646170e385e0cc95b6b2b33d2cfbfae`. The incorporated governance
baseline remains `27672e6820c3c92e2fc5a5036fcc815bde9b338f`.

The adopted scope is ordinary trusted Tier 1 Linux interpreter and tool
provisioning criteria only. The failed Windows-supervised WSL operation is not
reclassified, repaired or authorized. R2 remains unchanged wherever applicable,
including complete C1–C12, all 30 C12 cases and native platform qualification.
Tier 2 containment and Tier 3 qualification cannot be inferred from this adoption.
The preceding Package 0 amendments and their separate restrictions are unchanged.

### Preserved snapshot identity and provenance limitations

The owner accepts the eight-file preservation remedy with its documented
provenance and durability limitations. The snapshot is
`SEC003-T1-LINUX-PROVISIONING-DRAFT-01-local-preservation`, under
[`docs/security/sec-003/t1-linux-provisioning-draft-01/`](../security/sec-003/t1-linux-provisioning-draft-01/).
The exact adopted prospective contract representation is
[`draft.md`](../security/sec-003/t1-linux-provisioning-draft-01/draft.md).
The separate
[`preservation-manifest.json`](../security/sec-003/t1-linux-provisioning-draft-01/preservation-manifest.json)
identifies seven content files; its own identity is recorded externally here.
All identities below cover complete preserved raw bytes using SHA-256:

| Preserved file | Bytes | SHA-256 |
|---|---:|---|
| README.md | 1,043 | `3EB993E996E78ADCB385A43E8E3D97F02B3BF6EA6AD96BCA7BA2CCF699516FF5` |
| draft.md | 17,974 | `8FC0714B5A8C624861609CC9A7A6B707D264ED667733AF476199DA950D785ADD` |
| edr-report.md | 8,391 | `A9689584A0DCDD63E68B9927A1EA2FEB6A4FBEEF4FD9F82AA014B4136F781124` |
| evidence-matrix.md | 1,703 | `F727165D791216026E290666D18E83E96D18D25B2ABBAAAB76CCF5CA7B9782D0` |
| manifest.json | 1,308 | `EDD98EE87347E2B806D3C5745EE4441F1BC05BD087430DFDCC9E20E6DDBFBE72` |
| owner-disposition-supplement.md | 821 | `BE97DF92DB57D2C02DDC59162EF8E56B4D8E677E17B8F7FAA636EC7D69971C3C` |
| preservation-manifest.json | 5,583 | `9197F04A84F53B3E193738CDCF40C8E515A875D1D2E55DDDE256CBC02CCDC2AF` |
| section-8-static-verification.md | 9,811 | `AA7512E9181BACA2FD0939FAA04F0FD3C314AE63E50426F94F0713605A6EED82` |

The logical reviewed draft and this serialized preservation snapshot remain
distinct. The original logical draft has no authenticated whole-packet digest.
The recovery transcriptions are not certified original Codex file bytes. Current
byte correspondence establishes preservation relative to these identified files,
not retrospective authorship, complete approval provenance or historical fidelity.
The unchanged `manifest.json` is the recovery-candidate manifest; it is not
independent provenance authentication. No recursive or whole-packet digest is
claimed. Flush/readback observations do not establish physical durability,
power-loss persistence or resistance to privileged tampering.

The preserved files remain immutable. Their `PROPOSED / NOT ADOPTED` and similar
labels describe the retained earlier dispositions. The current owner's ADOPTED
disposition supersedes those labels only for prospective contract status. It does
not rewrite the reports, alter their review coverage, certify missing history or
supersede any execution, qualification, security or budget hold. Evidence and
review reports remain evidence records, not additional execution authority.

### Section 8: narrow static-interface condition satisfied

The owner accepts
[`section-8-static-verification.md`](../security/sec-003/t1-linux-provisioning-draft-01/section-8-static-verification.md)
as satisfying only the before-adoption requirement concerning selected-version
flags, exit semantics and machine-readable report schemas for uv 0.13.5,
pip 26.2.2 and pip-audit 2.10.1. The separate
[`owner-disposition-supplement.md`](../security/sec-003/t1-linux-provisioning-draft-01/owner-disposition-supplement.md)
records that narrow acceptance and remains a newly supplied decision, not a
recovered historical message. This adoption record does not independently repeat
or extend the static verification. The report's documented interface limits
remain controlling inputs to any later implementation design.

That acceptance does not qualify tool artifacts, complete dependency closures,
bundled/vendored components, bootstrap trust, native dependencies, actual flags
or schemas at runtime, reproducibility, installation, inventories, audits or
failure handling. The reported prior independent EDR PASS applies to prospective
contract design only; it is not a fidelity verdict on this preservation snapshot,
a runtime verdict or the final-diff EDR of this adoption documentation package.

### Outstanding gates and retained governing status

Adoption discharges only the prospective contract-adoption decision. All other
applicable prerequisites remain open, including:

- Exact approved platform/image/TCB, storage paths, privilege and credential
  controls, source/egress policy, independent verifier and complete admission
  schedule, finite limits, evidence retention and cancellation authority.
- Independent artifact authentication and custody; reviewed extraction
  implementation and native qualification; sealed-tree integrity and separate
  authority for interpreter execution. Retained artifact selections and archive
  policy are unchanged; neither the failed partial tree nor alternative builds
  are approved.
- Complete independent bootstrap/resolver/scanner qualification under Section 8,
  including closures, metadata, reviewed staged wheels, reproducibility/replay,
  inventories, strict complete audits and finite clean/negative controls before
  application solving. Static-interface acceptance is not tool qualification.
- Conservative cumulative budget reconciliation, certified finite headroom and
  separately authorized allocations. The 36,000-machine-second ceiling and all
  counters remain unchanged; exhausted allowances are not revived or transferred.
  Pilot maxima are not available allowance and their scheduling issue remains.
- Separate implementation, acquisition, installation, interpreter/tool execution,
  pilot and later application-work authorizations. Adoption grants none of them.
  All eight outputs, complete metadata closure, L = I = A, audits, replay,
  synthetic feature evidence and the full approved native matrix remain required
  for global SEC-003-1 acceptance and later consumer migration.
- Mandatory Windows 11 24H2 x64 qualification across the approved interpreter
  builds, profiles and applicable aliases; Linux, WSL or hosted Windows results
  do not substitute. SEC-003-2/3 ordering and local-first/privacy rules remain.
- **Pillow 12.3.0: UNQUALIFIED pending independent security/advisory reassessment.**
  No historical retention preference, static verification, EDR or adoption accepts it.

This package requires its own independent final-diff EDR covering scope,
provenance, internal consistency, security boundaries and byte/diff integrity.
Prior EDRs do not satisfy that gate. Review status must be reported against the
exact reviewed snapshot; this record supplies no new historical review receipt.
No commit, push, PR, merge, workflow change or publication is authorized here.

**Current governing status: prospective T1 contract ADOPTED; SEC-003 OPEN;
Stage 1B NO-GO; R2 UNCHANGED; Pillow 12.3.0 UNQUALIFIED;
Tier 1 pilot HOLD / NOT AUTHORIZED; implementation, provisioning and
qualification NOT AUTHORIZED.**

## CA-OPS-EFF-001 — Evidence reuse and bounded Codex work

Status: PROPOSED / NOT ADOPTED. Requirements below become operative only
after explicit owner adoption through applicable review/change control.
This section grants no execution, publication, resource or follow-on authority.

1. Evidence-first blocker handling. Before reporting BLOCKED for missing
   context, consult the current task, applicable authorized handoff,
   governing contracts and their exact relevant source references. Use a
   bounded lookup: named location, governing locator and directly linked
   original only. Classify each dependency as:
   (a) not supplied in this conversation;
   (b) available in an authorized local source;
   (c) present but unauthenticated for the claim;
   (d) unavailable at its recorded location; or
   (e) genuinely missing or inaccessible within authorized scope.

   These distinguish conversation availability, source availability and
   authentication; they may coexist. Record exact path/section, observation
   and claim affected. Conversation absence alone is not a blocker when
   sufficient authenticated local evidence exists. An unauthorized source
   remains inaccessible; a summary never replaces an original required by
   the governing contract. Stop only the dependent work and report the
   smallest authorized resolution; preserve stricter task/global stop
   rules. No speculative recursive search, historical-session recovery or
   automatic new investigation.

2. Reusable preservation baseline. Use an owner-designated versioned
   baseline containing repository identity, worktree, branch, exact
   HEAD/task-authorized base, raw index length/SHA-256, staged/unstaged
   expectations, exact protected paths and raw working-tree lengths/SHA-256,
   source attribution and freshness. Authenticate the baseline to its
   authorized source and compare current observations at entry, exit and
   governing checkpoints.

   Hash correspondence is not independent proof of provenance, approval or
   security. Reuse available baseline values; request only unresolved
   missing values or owner disposition of a discrepancy. Never reset,
   repair, silently refresh or overwrite a mismatched baseline. A legitimate
   authorized state transition requires a separately recorded successor
   with reason, authority, predecessor and applicable checks; it cannot
   erase earlier evidence. Adoption-related edits/staging also require the
   correct successor rather than reusing a stale index baseline.

3. Proportionate reasoning. Recommended effort: Low for mechanical checks
   and simple lookups; Medium for ordinary planning, documentation and
   bounded analysis; High for complex security, architecture and adversarial
   EDR. Explicit owner effort and mandatory review requirements prevail.
   Recommendations are not enforced settings or token/cost guarantees;
   disclose unavailable setting evidence. They never reduce scope,
   controls, independence, acceptance predicates, context-budget discipline
   or accounting obligations.

4. Minimal sufficient reporting. Reference prior evidence by source,
   revision or digest, claim, coverage and freshness. For unchanged
   conditions report the baseline ID, current verification performed,
   match/delta and blockers. Reuse prior results only while identity,
   environment, scope and freshness predicates remain applicable.
   Changed/advisory-sensitive predicates require their governing refresh,
   not repeated unrelated checks.

   Preserve full original evidence and complete reporting whenever required.
   Concision cannot omit failures, uncertainty, missing coverage, authority
   limits or mandatory final evidence.

5. Bounded blocker resolution. Report the exact prerequisite, observed
   condition, why it prevents the named next action and smallest owner
   decision or authorized action needed. Separate unavailable evidence,
   failed evidence, unqualified evidence and missing authority. Do not rerun
   failed work, recover sessions, provision resources or commission
   follow-on investigations under this rule. Continue independent work
   only if the task permits and no broader stop condition applies.

6. Security and governance invariants. Efficiency does not weaken SEC-003
   OPEN / Stage 1B NO-GO, complete R2 requirements and original applicability,
   dependency-integrity qualification, independent EDR/final-snapshot review,
   preservation, source provenance/auditability, owner approval or execution
   admission.

   Pillow 12.3.0 remains UNQUALIFIED pending independent security/advisory
   reassessment; Pillow 13.0.0 remains UNQUALIFIED. Full-program execution
   admission remains BLOCKED. Existing explicit tier applicability/sequencing
   amendments remain limited to their exact terms; efficiency supplies no
   new waiver.

   No tests, scans, installation, provisioning, WSL, CI, execution, resource
   admission, accounting change/reset/refund, commit, push, PR or merge is
   authorized by this rule. Existing context thresholds, protected-data
   rules and historical failures remain controlling. The SEC003_HANDOFF.md
   packet is a locator and preservation record, never an independent source
   of execution authority.

## SEC003-SINGLE-VM-ADOPTION-01 — Prospective Tier 1 architecture amendment

**Status: PROPOSED / NOT ADOPTED.** This amendment becomes operative only
after explicit owner adoption through applicable repository review/change
control. Preparation and an EDR PASS do not adopt or publish it.

### Scope, precedence and planning attribution

On adoption, this amendment expressly supersedes the previously accepted
two-VM Azure architecture solely for ordinary trusted Tier 1 Linux
interpreter/tool provisioning. The preferred prospective architecture is
**one disposable Azure Ubuntu 24.04 x86-64 VM with protected C/V/W/S roles**.

The owner's planning context is SEC003-PREFLIGHT-SCHEDULE-01,
SEC003-PLATFORM-01-R1, SEC003-AZURE-DESIGN-R1/R1A,
SEC003-ASSURANCE-PROPORTIONALITY-01, SEC003-SIMPLIFICATION-01 and
SEC003-SINGLE-VM-DISPOSITION-01-S1. The owner reports that the latest successor
proposal received independent EDR PASS WITH NOTES. These are owner-attributed
planning inputs, not independently authenticated repository artifacts or a
review receipt for this amendment.

The [adopted prospective provisioning contract](../security/sec-003/t1-linux-provisioning-draft-01/draft.md),
Sections 1–12, and its adoption record above remain controlling except for
the exact architecture replacement and prospective §11 custody provision
below. Its preserved snapshot and historical reports remain immutable.
This amendment changes no other applicability, sequencing or acceptance rule.

### Protected roles and retained assurance

The single VM remains trusted infrastructure. The approved host/image,
kernel, privileged platform services and authorized control/verifier stack
remain within the trusted computing base. Same-host privileged compromise
is outside the assurance claim. Ordinary Tier 1 provisioning does not claim
containment of deliberately hostile execution or Tier 2/3 qualification.

C/V/W/S SHALL be separately identified, protected roles. Before admission,
the owner-approved §3 schedule SHALL bind their responsibilities, principals,
privileges, storage roots, access and measurement boundaries. The design
SHALL preserve §5 namespaces and write restrictions, §9 credential/configuration
and network restrictions, and §11 independent evidence requirements.
Role labels, process/account separation or sharing one VM do not by themselves
establish those properties. Enforcement mechanisms require implementation
review and their applicable authorized qualification; none is qualified here.

All mandatory Tier 1 C1–C12 predicates remain unchanged. The independent
verifier SHALL obtain policy and expected inputs outside producer control,
directly check required identities and measurements, and check the complete
retained evidence namespace. A producer-controlled second process is
insufficient. Preserve bounded capture, complete capture/flush/close/readback
lifecycle, explicit unavailable observations, failures and independent final
evidence review. Job exit, producer assertions or architecture adoption cannot
substitute for that evidence.

### Sole prospective §11 custody provision

A future task MAY submit for separate explicit owner approval a sanitized,
enumerated evidence envelope for transfer. That approval SHALL identify the
exact source and destination, files and identities, permitted content,
sanitization and provenance, access, finite bounds, retention/disposal and
custody verification. Sanitized derivatives SHALL be identified as derivatives;
they do not replace complete original evidence retained under §11 or waive
independent verification.

**Adoption alone grants no evidence-transfer authority.** No transfer is
approved here. This provision supplies no bulk evidence-tree, environment,
cache, interpreter-archive, protected-data or raw application-log upload
authority. All other §11 requirements and protected-data exclusions remain.

### Unchanged gates, accounting and status

The exact interpreter selection and archive policy (§§4–7), tool selections
and complete qualification (§8), finite controls (§12), full approved native
matrix, all eight outputs, Windows requirements and SEC-003-2/3 ordering
remain unchanged. Complete R2 C1–C12, all 30 C12 cases and native qualification
remain mandatory wherever R2 originally applies; no operation is reclassified.

The 36,000-machine-second ceiling, historical consumption, counters and
exhausted/non-reusable allowances are unchanged. Consolidation onto one VM
does not reset, refund, transfer or reclassify accounting, certify headroom,
or create an allocation. Existing reconciliation and admission gates remain.

Adoption authorizes no implementation, Azure provisioning, acquisition or
package download, installation, interpreter/tool execution, qualification,
pilot, CI, spending, evidence transfer, migration or publication. Each action
requires its own applicable authority and gates. No commit, push, PR or merge
is authorized by this amendment.

**SEC-003 OPEN. Stage 1B NO-GO. R2 UNCHANGED.**
**Pillow 12.3.0: UNQUALIFIED pending independent security/advisory reassessment.**
**Pillow 13.0.0: UNQUALIFIED. Tier 1 pilot HOLD / NOT AUTHORIZED.**
**No operational authority.**

Owner adoption clarification — SEC003-SINGLE-VM-ADOPTION-01

The owner approves prospective adoption of SEC003-SINGLE-VM-ADOPTION-01, identifying the exact amendment published through PR #447 at ce61ef30608fc2ceccedd92ca5cf87a0170ae2b6. This supplies owner approval; PR #447 supplies publication evidence. This clarification becomes operative only after completion of applicable repository review/change control and any separately authorized recording/application required by that process. Until then, the amendment remains PROPOSED / NOT ADOPTED. Once operative, this clarification supersedes that label for prospective governing status only and authorizes no operation retrospectively. Its effect is limited to the amendment’s stated scope, including its unchanged bounded prospective §11 custody provision.

SEC003-SINGLE-VM-ADMISSION-01/S1 is approved separately as a documentation-only planning baseline, including its independent EDR PASS WITH NOTES. Its proposed values and UNBOUND entries do not constitute operational approval or admission. All mandatory security predicates, qualification and independent-review gates, original R2 applicability, native Windows/full-matrix requirements and protected-data rules remain unchanged.

The 36,000-machine-second ceiling, historical consumption and uncertainty, counters and exhausted/non-reusable allowances remain unchanged. S1’s 7,200-machine-second envelope remains proposed and unallocated; no headroom is certified.

This decision authorizes no implementation, provisioning, acquisition, installation, execution, qualification, spending, evidence transfer or repository/publication action. SEC-003 OPEN; Stage 1B NO-GO; R2 UNCHANGED; Pillow 12.3.0 UNQUALIFIED pending independent security/advisory reassessment; Pillow 13.0.0 UNQUALIFIED; Tier 1 pilot HOLD / NOT AUTHORIZED.

## Canadian Phase 1A — single-use attended-deadline exception

I approve prospective adoption, through existing applicable policy change control and binding independent SENTINEL acceptance, of a single-use exception to the equal-or-stronger externally enforced deadline requirement for the exact revision 105 Canadian Phase 1A trusted-code validator workload only.

Permit the existing attended, non-elevated owner-operated procedure with independent Task Manager PID/command-line observation, a termination-request target of 25 seconds and observed-cessation target of 30 seconds. A missed target, ambiguous process identity or unconfirmed cessation fails the attempt without retry. This is expressly not hard externally enforced termination or general runtime admission.

Preserve exact driver/input/runtime identities, read-only handle protection, offline conditions, the retained advisory and trusted-code credential-risk acceptance, sanitized result and cessation receipt, single-use expiry and independent acceptance. No private collection mutation, automated agent execution, new dependency or other workload is included.

Record and independently confirm effective adoption using the existing governing authority, not a new governance document. If normal repository change control is required, identify the exact amendment and obtain the separately required owner authorization before modifying anything. Do not place or execute files until separately authorized after binding PASS. No other hold, policy or permission changes. C$0.

Scope binding: [AXIOM strategic review](https://chatgpt.com/space/page_d635b1b2596481918d0340656a3ca11b), revisions 105 and 108; CPython 3.12.10 AMD64 executable SHA-256 `4d6f5f81a4bca11191c4c7c6b43632694d0a4ce74e068619d8fdc161d469859a`; driver `bf0dc34143cad109690e7cbfd8b2939735ce5796d618029c88a2fada10159826`; candidate `4d3f183263665d8b0f27e5cb458fc131707de54ea7daee767e4a4a21b2a8810c`; validator `9962d1f02be7547e01935d1bd8c15ac98709c76f907fc3d4e414f70ea999158e`; schema `d08398fb07503717b81eb0382e9d7cafb9eba68c9dc307e26713e991340f9977` (SHA-256). The existing single-use risk acceptance expires upon the first attempted invocation or December 29, 2026 at 05:00 UTC, whichever occurs first. These identifiers restate the retained scope and expiry; they confer no additional authority.

## Controlled maintenance and hosted Tier 1 qualification

This section takes effect only through explicit owner adoption and applicable independent review and repository change control. It governs ordinary trusted development only. Preserve all historical selections, snapshots, failures, counters and holds. Nothing here authorizes an operation.

A documented security advisory, loss of security support or loss of a required security control may trigger a successor interpreter, dependency or tool baseline. Retain the predecessor until the successor is approved. Block unsafe use meanwhile. In a separate record freeze the predecessor, trigger, workload, platform, build, sources, release and upload boundaries, exact artifacts, sizes, digests, complete closures, configuration, evidence identities and expiry. Specify each changed selection and justify each cutoff exception. Leave all other pins and exclusions intact. No floating selection, automatic upgrade, fallback or repair is allowed.

For that record alone, independently review the delta and all affected compatibility, provenance, bootstrap, native security, advisory, reproducibility and integrity predicates. Reuse accepted evidence only within its proven identity, scope and freshness. Obtain explicit owner approval and applicable change control before substitution. Approval fixes the selection only. Qualification and admission remain separate. A change or expired predicate blocks dependent use pending reassessment.

Distinguish prospective successor selection, bounded qualification authority and operational acceptance. Evidence obtainable only during qualification may remain explicitly pending at selection approval, but must be independently established before the dependent operation is admitted. No selection approval, qualification permission or successful partial result substitutes for a later applicable acceptance gate.

For an approved successor only, its frozen selections replace conflicting interpreter and cutoff selections and substitution prohibitions in the Linux adoption record and incorporated sections 4, 7 and 8. Section 6 and the archive-specific parts of sections 3 through 7, 11 and 12 retain full force for archive work, with independently approved artifact-specific constants for a successor archive. No transfer of historical archive counts or qualification is permitted.

An independently reviewed and explicitly adopted provider-managed Tier 1 provisioning profile may use existing approved hosted facilities. Its applicability record shall identify the controlling security outcomes in the Tier 1 C1–C12 matrix and adopted provisioning sections 3–12, the mechanisms satisfying those outcomes, their evidence and trust limits, and the exact implementation-specific provisions superseded for that profile.

Archive acquisition, extraction, filesystem topology, principal separation and measurement mechanisms specific to another provisioning method shall not be mandatory solely because they appear in that method's contract. Where such mechanisms protect an applicable security outcome, the approved replacement must independently establish sufficient protection against the declared Tier 1 threat model. No unresolved security outcome may be omitted.

Preserve authenticated interpreter and artifact identities, trusted bootstrap, integrity through use, separate application and audit environments, protected-data and credential exclusion, approved source and network boundaries, complete dependency and advisory coverage, finite resource limits, accounting, applicable reproducibility and negative controls, and independent final evidence review.

A hosted runner label, version match or successful job alone is insufficient. Provider-managed qualification does not establish hostile-code containment, privileged-compromise resistance, Tier 2 or R2 compliance. Actual archive work remains governed by its applicable archive requirements.

Qualify each named workload against its actual inputs, evaluated closure, operations, platform and claims under the existing assurance tiers. Record applicability and evidence for each control. Require prior independent bootstrap and tool qualification, complete installed and audited correspondence, finite controls and accounting, protected evidence and independent final review. A focused result cannot qualify the Core pilot, shared consumers or a wider lane. No change to higher tiers, original R2 scope, global acceptance, privacy, separate owner gates or merge rules.

## SEC-003 — prospective trusted Tier 1 resource accounting

This amendment takes effect only through independent binding acceptance, explicit owner adoption and applicable protected repository change control. It applies solely to a prospectively approved, named ordinary trusted Tier 1 workload and its independently reviewed provider-managed profile. Classification follows actual operations and risk, not labels. No R2, Tier 2, native Windows, hostile-input, shared-consumer, release or global SEC-003 requirement is superseded. No operation, transfer, allocation or execution is authorized by this text.

Preserve the original 36,000-machine-second ceiling as the unchanged historical baseline and retain every historical counter, conservative envelope, overrun, exhausted allowance, failure and unresolved consumption. No retrospective reclassification, reset, refund, transfer, borrowing or certification of historical headroom is permitted. An approved prospective allocation under this amendment expressly permits additional lifetime resource consumption, separately recorded and acknowledged by the owner. For that exact allocation only, this prospective basis replaces the requirement in Provisioning section 10 lines 271–279 and corresponding CONTRACT cumulative-headroom provisions to certify a remainder from the historical ceiling before admission. All historical accounting and other holds remain binding. It grants no reusable general allowance.

Every actual workload, interpreter, package, application or computational tool execution; artifact acquisition, bulk transfer, extraction, installation, hashing, scanning, automated evidence verification, replay, automated review workload or computational failure handling and cleanup must remain inside an independently eligible, enforceably finite computational resource reservation. Only the exact control-plane operations enumerated below may use the administrative basis. Read-only status does not make computation administrative. Bind the exact workload and dependencies, actors, provider/control/verifier identities, authorized attempts, prospective reservation unit, fixed number of reservations, aggregate maximum including all participating reservations and concurrent activity, stage limits, cancellation boundary and reserved capacity sufficient for evidence and closure before admission. Charge every participating computational reservation and ancillary computational operation, including independent verifier-controlled computation; no producer-dependent self-verification. Use independent provider or equivalent accepted records to reconcile actual identities, bounds, completion and cancellation. Do not claim physical cessation or measured machine-seconds from a provider terminal record. Reject missing or failed controls, late, cancelled or incomplete attempts, and retain available evidence. No automatic retry, fallback, fan-out, chaining, renewal or use of closure reserve for substantive work.

Only the following narrowly enumerated low-risk administrative activities may instead use a prospective finite action and data budget: explicit owner authorization and recording; independent adjudication, including one or more explicitly enumerated bounded designated AI-assisted judgment turns over authenticated independently verified retained evidence without autonomous tool chaining or computational verification; exact allowlisted read-only retrieval of existing provider metadata, independently generated evidence or receipts within approved small response boundaries; and narrowly authorized retention, readback and documentary reconciliation of approved evidence and terminal records. No package or executable acquisition, bulk transfer, arbitrary browsing, shell, interpreter or computational tool invocation, hashing, scanning, automated checks, computational evidence generation or cleanup, unrelated mutation, protected-data access or disclosure, or authority expansion is permitted under this administrative category. Exact native read-only connector calls and narrowly authorized documentary/evidence-record writes are permitted only as explicitly enumerated above and in the accepted schedule. If classification or eligibility is uncertain, stop; no reclassification to evade computational accounting. Applicable input authentication and complete independent verification remain mandatory before dependent admission or acceptance.

Constitutive owner authorization and designated independent schedule-acceptance decisions are governance acts under existing applicable authority, not dependent admitted operations under the schedule they establish; the decisions themselves do not require a prior schedule under this amendment. This distinction does not exempt supporting operations: every actual retrieval, AI-assisted review, verification, computation, transmission or record-handling activity needed to support or document those decisions must have already valid, applicable bounded authority and accounting under the controlling requirements before it occurs, according to its actual classification. No self-authorization, reliance on the schedule being established, retrospective authorization or unaccounted bootstrap activity is permitted. If necessary entry evidence cannot be established legitimately under existing applicable authority, admission remains blocked. Before any dependent admitted administrative activity, obtain exact owner authority and independent acceptance of a finite schedule covering named actors and permitted operation types, immutable source/attempt/record identities, numeric maximum counts of authorized interface operations per actor/action and in aggregate (including failed, cancelled and closure attempts), request/response and cumulative byte/record limits, absolute expiry, approved endpoints/destinations, minimum access, approved content schema, retention/disposal parameters, independently accessible activity receipts and terminal reconciliation. Include bounded admission/reviewer/administrative closure activity without requiring repeated historical reconstruction. Verify available preventive access, identity, input/output/data and scope controls; use provider-enforced limits where available. Enumerated request and expiry bounds that are not technically enforced are authorization limits, not physical resource caps. Independently reconcile actual operations and available provider/native records against the schedule; actor assertions alone are insufficient. Ensure reviewer operations and closure are included and independently auditable. Invocation consumes the single-use start authorization; only the remaining enumerated activities and reserved closure within the original limits and expiry remain authorized. At expiry stop; missing required closure evidence rejects the attempt. Missing, excessive, unauthorized, unsafe, unclassifiable or unverifiable activity permanently rejects the attempt; stop further substantive work, preserve permitted available evidence and record uncertainty. No retries, additional retrieval, renewal or cleanup except separately enumerated permissible closure actions within the original bounds. No retry or after-the-fact acceptance can repair a rejected attempt.

This narrower administrative basis accepts, only on explicit owner approval and independent acceptance of the exact schedule and controls, reduced preventive administrative resource assurance: excess requests, timing or service resource use may be detected and rejected only after occurrence; underlying service latency, inference and machine consumption may remain unknown. A bounded action or data allowance is not a certification of zero consumption or an enforced machine-second ceiling. Record known resource measurements and unknowns, actual actions, limits, failures and rejected attempts; never invent consumption or claim that ex-post rejection reverses excess. Verify C$0 facilities and no paid commitments; require approved read-only source access and exact separately authorized evidence-record writes only, exact evidence identity, protected-data and credential exclusion, authorized disclosure/custody and finite retention. Where necessary preventive access or independently accessible evidence is unavailable, do not admit. Administrative closure records and reconciles; it never executes computational cleanup or waives required closure evidence.

Before dependent computation or final acceptance, independently establish the applicable complete resource schedule, actual control evidence, trust and scope limits, evidence integrity, admission predicates and separation of application, audit and verifier work. Owner authorization, profile/selection adoption, computational and administrative resource admission, acquisition, installation, execution, disclosure, qualification, protected change control and final independent acceptance remain separate as applicable. Preserve all other requirements, including runtime and dependency security, provenance/bootstrap, installed-to-audited correspondence, authorization, privacy, failure handling, applicable R2 and global acceptance. No automatic successor action follows. A missing predicate blocks dependent activity. C$0 incremental expenditure.

### Collection Intelligence — Single-use trusted synthetic functional verification

Solely for the independently accepted Collection Intelligence successor of 8,525 bytes, SHA-256 83739f4d869003dbc1d9944cbbda76894f05754f7eeb870b29ffbd894f206895, against its seven authenticated compatible source preimages and exactly 29 unchanged synthetic tests, the owner may prospectively authorize one isolated ordinary functional-verification attempt using a separately independently accepted standard GitHub-hosted Ubuntu 24.04 x64 job in the existing public repository.

This authorization class produces scoped behavioral evidence only. It does not establish SEC-003 dependency/runtime qualification, native Windows eligibility, hostile-code containment, R2 qualification, shared-consumer acceptance, release readiness or permission to deploy or integrate. It shall not be transferred to Dashboard or another workload.

For this exact attempt only, replace the pre-execution requirement for complete independent interpreter/bootstrap/native-library installed-to-audited correspondence with a declared provider-managed trusted runtime basis: independently review the provider identity, current image support, actual intended interpreter and fixed source/test scope; admit no third-party installation, untrusted executable or private input. Record actual runner image, interpreter identity and application import origins, review materially applicable known security findings, and refuse unresolved material risks to this workload. Unknown exhaustive runtime composition remains disclosed and cannot be represented as security qualification.

Replace the all-participant enforceable computational-reservation requirement for this attempt with a single owner-authorized provider job, one attempt, hard configured job timeout of at most ten minutes, shorter bounded substantive test stage, provider cancellation controls, minimum bounded evidence output and independently accessible terminal records. No retries, reruns, matrices, fan-out, automatic dispatch, additional jobs, persistent services or paid commitments. Setup, source verification, testing and capture remain within the same job. Supporting documentary review and record handling use separately bounded named actions under existing applicable authority. No unbounded ancillary computation or claim of measured machine-seconds or verified physical cessation. Preserve the original historical ledger and explicitly record any additional prospective lifetime use.

Require an independently reviewed exact workflow and source/test identities; a provider-controlled disposable VM; public-safe allowlisted source/synthetic inputs; no private collection, credentials, repository history, injected secrets, OIDC, write-capable repository tokens or other consequential access; no dependency setup, pip, broad test discovery or intentional application networking. Use approved public source retrieval only and disclose any residual provider egress capability. Actual unexpected dependencies, prohibited effects, identity discrepancies or missing required controls permanently reject the attempt.

The verifier shall independently establish expected source and test identities, review the frozen job and scope, obtain authoritative provider run and terminal evidence independently of producer assertions, and control or approve the first authoritative test invocation. SENTINEL shall independently adjudicate the exact result. No required producer-first duplicate run or separate dependency-audit computation is imposed for this reduced-scope claim. A material discrepancy requires rejection, not an automatic rerun.

A functional PASS requires exactly 29 specified tests executed and passed, zero failures, errors, skips or substituted behavior, exact accepted source/import correspondence, zero unintended third-party application imports, complete independently verifiable result evidence, compliant scope and bounded terminal completion. Cancelled, late, missing or unverifiable evidence receives no acceptance credit. Preserve available approved failure evidence; do not infer lossless capture or physical teardown from a terminal record.

This clause prospectively supersedes only the inconsistent pre-test qualification, computational-reservation, independent audit/closure and isolation-assurance objectives identified above for this exact single-use reduced-assurance operation. Independent amendment review, explicit owner risk acceptance, protected repository adoption, exact workflow review, content/publication approval, separate attempt authorization and final binding SENTINEL disposition remain mandatory. No broader holds, production security requirements, affected-consumer regression or merge gates are lifted. First attempted invocation irrevocably consumes the single-use start authorization. Only the remaining expressly authorized activities for that attempt, including permitted evidence capture, cancellation handling, terminal reconciliation and independent adjudication, may proceed within their applicable approved bounds and expiry. No new invocation, retry, renewal or automatic successor operation is authorized. Missing required completion or closure evidence permanently rejects the attempt.

### Collection Intelligence — Single-use inert SBOM evidence inspection

Solely to establish the four required Python package revisions for GitHub-hosted Ubuntu 24.04 x64 image 20261129.29.1, permit one separately authorized, independently reviewed inert evidence inspection of official GitHub release asset 832157719, produced by run 47332699866.

Expected compressed size: 30,188,762 bytes.
SHA-256: 8ea3c6b94ba56cb80b6180080ed2995e384458db47020f0accfa5489e4041e7f.

For this exact operation only, replace conflicting all-participant computational reservation and exhaustive inspection-tool qualification prerequisites with a prospective, explicitly accepted artifact-specific risk-based evidence-handling schedule. This is computational evidence inspection, not administrative reclassification.

Use an existing non-elevated owner-operated or independently controlled facility, supported by an approved existing browser and inspection tools. Require:

- One official-source download, exact byte-count and SHA-256 verification before opening.
- One expected regular JSON member; reject unexpected members, links, unsafe paths and ambiguous contents. No arbitrary extraction or execution.
- Bounded read-only archive inspection and parsing, with a preventive cumulative expanded-data ceiling of 512 MiB enforced during decompression and before excess data is materialized. The exact procedure shall establish appropriate parser input, nesting, allocation and output limits, or explicitly identify and independently accept any remaining non-enforceable resource exposure. Archive-declared sizes alone are insufficient. Reject unsupported archive structures, ambiguous package records, exceeded limits or unavailable required controls. No unrestricted extraction or parsing fallback.
- No private inputs, project credentials, installations, automatic retries, unrelated access or external disclosure.
- Exact named operators, approved custody, inspection and verification stages, finite action/data limits, explicit expiry and reserved closure time.
- One authoritative inspection under independent control or observation, preserving independently accessible source identities, actual records, digest and terminal evidence. A second verification pass is permitted only if specified within the accepted finite schedule.
- Extract only the required records for python3.12-minimal, python3.12, libpython3.12-minimal and libpython3.12-stdlib, preserving package identity and source correspondence.
- Stop on any control failure, mismatch, excess, incomplete evidence, cancellation or expiry. No automatic successor operation.

Explicitly acknowledge residual parser risk and reduced preventive machine-resource assurance. A human-attended deadline is an authorization boundary, not proof of enforced machine-time limits or physical cessation. Preserve unknown consumption as unknown and acknowledge additional prospective lifetime consumption without resetting historical counters.

This provision shall not qualify an interpreter, admit any application workload, authorize release publication, transfer historical exceptions or supersede any other hold. The independently accepted artifact-specific schedule shall constitute the applicable prospective resource-admission basis for its expressly enumerated acquisition, hashing, archive inspection, bounded parsing, independent verification and computational closure operations. Those exact operations shall not require a separate enforceably finite computational reservation. Supporting operations outside that schedule remain subject to existing applicable authority and accounting. No activity may rely on an unadopted provision, retrospective authorization or an unapproved schedule. Independent review, explicit owner risk acceptance, protected adoption, exact procedure approval and separate single-use authorization remain mandatory.

### FLYWHEEL — bounded public-evidence workflow feasibility pilot

For the single independently accepted and separately owner-authorized public-evidence FLYWHEEL pilot defined by the Stage 12 Controlled Recursive Learning Contract's bounded public-evidence workflow feasibility pilot provision, its expressly enumerated provider-request, token, data, action and cost accounting basis takes precedence over conflicting finite computational-reservation requirements solely for the exact admitted pilot and supporting operations. This exception supplies neither general runtime eligibility nor execution authority. All historical accounting, independent acceptance, protected evidence, wider holds and separate owner gates remain unchanged.

### Collection Intelligence — exact E1 exposure-removal successor identity

For the existing, unconsumed single-use Collection Intelligence trusted synthetic functional-verification lane in the immediately preceding L1301–1317 provision, substitute solely the ordered two-patch source identity of 10,127 UTF-8 bytes, SHA-256 468891b762ea75b63833b1daab2b010ff0af431d0484ef0872d046454ceb0a4a: the retained 8,525-byte patch SHA-256 83739f4d869003dbc1d9944cbbda76894f05754f7eeb870b29ffbd894f206895 followed, without delimiter for identity computation and applied separately in that order, by the 1,602-byte fixture-only patch SHA-256 0fbdfc77573eacd52e15347b31a27db0e6ced9618f238983689416f867b2bf96, against the same seven pinned preimages at 731078c2953198c25af8745a9ad11373d04674ec. The retained product implementation is unchanged. The 29 exact test identities, inputs, assertions and substantive behavioral coverage remain mandatory; only the three named synthetic fixture directory creation/lifecycle operations differ, resulting in test_collection_intelligence.py postimage 22,912 UTF-8 bytes, SHA-256 61f02c2568f5bb9ca4b7644511234305ecbc18fd56753dde5507b61bd4ea2c28. For this verification lane alone, the three fixtures may retain bounded synthetic scratch output in the provider-managed disposable VM rather than invoke recursive cleanup. No physical deletion or teardown assurance may be inferred. This does not authorize these fixture modifications in the product or ordinary merged test suite.

Substitute the reviewed self-contained dormant workflow of 335,104 UTF-8 bytes, SHA-256 ac8773b37bd855b88edc31a53ade5c2e5ea9db09680ed549b1a5b9798585d2d4, for the earlier dormant curl-based workflow. It locally decodes exactly the authenticated seven public-source preimages and verifies their byte counts and SHA-256 identities, the two ordered patches, and all seven expected postimages; no job-initiated source networking, successful application TLS-module import, or recursive Python directory cleanup is permitted. Requests for ssl or _ssl must fail before loading with narrowly scoped ModuleNotFoundError semantics; preloaded or actually loaded TLS modules reject the attempt. The expected standard-library optional-SSL fallback must be established before test discovery. The three unbound admission values still require separately independently accepted binding, exact workflow review and protected publication. Retain the one-attempt, ten-minute provider-job limit, one-minute entry and three-minute test-step limits, four-minute fail-closed aggregate materialization deadline, provider cancellation, evidence and closure requirements. All other conditions of the existing reduced-assurance clause remain binding, including materially applicable security findings, independent review, original evidence access, single-use explicit invocation authority, no retries and final SENTINEL functional adjudication. This is a substitution, not an additional invocation, broader exception, or transfer to any other workload. The historical source-only STATIC PASS and prior dormant workflow are preserved as historical identities, not revived as an alternate authorization. No other holds or provisions are changed.

### Collection Intelligence — single-use diagnostic controlled verification

Solely for documentary-accepted DEF-CTRL-04 corrected diagnostic controlled verification, establish a distinct prospective one-attempt lane in the existing public adamo-sys/coin-analyzer repository. Bind the exact corrected inert manifest (26,950 UTF-8 bytes, SHA-256 7c6827407e206bda1786248ba7e99e7cb568402180e3ba531dde72dc52226815), controller control.py (79,864 UTF-8 bytes, SHA-256 54004566cfe3880315f9e3e508c967c0f0c7398403bc7c88841b042c7e8ca254, Git blob e7d5991ebd2326ae0ca286cc7c65c07c5bded88f), and dormant workflow .github/workflows/collection-intelligence-diagnostic-controlled-verification.yml (127,782 UTF-8 bytes, SHA-256 4b64d60ca97e78a8b39fa30bfdad504917b3b15dc3d28440fd544677dcd9a3c2, Git blob 17381056f52058095f5accedf63d4e4c447daef7). Its embedded accepted wrapper remains exactly 17,205 UTF-8 bytes, SHA-256 68d9db8262a50b1d3bc832ff8c255d4a66514c82aa9508dadf34b4f607e2f579, Git blob 0310bdf92cd9897406da1d50d2c4ba3a2d2b9c4f; the separate 341,748-byte dormant diagnostic-only substantive successor, SHA-256 1944d9cced0cc8592ede8315771d154a3d11d4c920a55b8a85bcf8bf5e2be5c0, Git blob 10cb39a452f4cf3ae7adc527ecc473b3164dc47e, retains its accepted documentary identity but gains no execution authorization. This lane contains no product implementation or substantive test execution. No prior consumed authorization is restored.

For this exact controlled workload only, following independent exact-text review, explicit owner acceptance of the disclosed residual risks, protected adoption, independent effective-adoption confirmation, separate protected workflow publication and independent effective-publication confirmation, and separate single-use owner start authorization, permit one owner-operated manual dispatch on refs/heads/main at its exact independently accepted published commit, actor and triggering actor adamo-sys, attempt 1, one standard GitHub-hosted ubuntu-24.04 x64 disposable job, empty workflow permissions, ten-minute configured job timeout, one-minute entry, four-minute aggregate fail-closed materialization deadline, each of nine fixed controller chunks at most one minute, three-minute control step. No checkout, artifact upload, cache, installation, source acquisition, application networking, credential exposure, OIDC, write-capable repository token, private input, product source or test execution, additional job, rerun, fallback, retry or expenditure. Only fixed public-safe synthetic data are admitted. Enforce original host interpreter/import-origin controls, TLS exclusion, prohibited-operation rejection, fail-closed limits, exact source/postimage integrity and protected-information suppression. A single controller process may compile the exact embedded wrapper once and execute it in at most 163 separate synthetic namespaces; exactly 169 enumerated control vectors across 34 families, no more than four fixture probes per vector, at most 29 substantive-shaped synthetic test entries per wrapper invocation (zero actual product tests), 32,768 characters per capture stream per vector, and at most 262,144 ASCII bytes aggregate native structured control receipts, apart from fixed shell/provider output and public source echo. No arbitrary raw captured output, exception values or restricted data shall be published.

Solely for this exact lane, replace inconsistent exhaustive pre-test interpreter/bootstrap/native installed-to-audited correspondence and all-participant enforceable computational-reservation requirements with the declared provider-managed trusted-runtime basis and exact finite provider-job and source/data/action schedule above. Independently confirm current published image, intended interpreter and all four applicable package revisions, known materially applicable security findings and the scoped documentary E1 evidence; reject unresolved material workload-specific risk. Bind only APPROVED_IMAGE_VERSION, APPROVED_PYTHON_MINIMAL_VERSION and APPROVED_EXPIRY_EPOCH once, through separately accepted exact three-value substitution; all other bytes unchanged. Reverse those substitutions to recover the frozen dormant workflow exactly. Independently verify the bound workflow byte count, SHA-256, Git blob, publication identity and current authorization before dispatch. The actual job must match the admitted Ubuntu image and four package revisions, system /usr/bin/python3 -> /usr/bin/python3.12, isolated startup and host runtime controls. Actual entry must occur no later than the absolute owner-authorized UTC expiry minus 900 seconds; completion must occur before expiry, with reserved closure time. No historical expiry reuse, automatic renewal, image fallback or substitution. Current billing eligibility must be verified as standard public hosted runner C$0, not a guaranteed account-wide spending cap. Unknown exhaustive runtime composition, provider egress capability, aggregate processor/memory consumption, exact queue wait, actual machine-seconds and physical cessation remain disclosed and cannot be represented as general security qualification or guaranteed physical/account-wide resource enforcement. Preserve historical accounting; record actual provider duration and newly authorized lifetime use separately, leaving unmeasured quantities unknown.

Before start, freeze an independently accepted finite supporting-operation schedule naming the owner, coordinator and eligible nonauthor verifier, the exact public repository, commit, workflow ID/path, admitted source identities and explicit absolute UTC expiry. The schedule permits only one read-only current identity/billing/eligibility reconciliation per participant, one independent three-value binding and exact publication verification per participant, one owner dispatch, at most one attributable cancellation request if needed, and terminal evidence retrieval by coordinator and verifier: each may use up to six read-only run/job/status observations and one complete original job-log retrieval, bounded to 4 MiB of decoded log data per retrieval, plus one inert reconciliation of the frozen record set. If evidence exceeds the bound or cannot be independently recovered before expiry, retain admitted available evidence and reject; no further operation without new explicit authority. These are procedural action/data limits with observed provider job time, not a measured machine-resource reservation. Ordinary required protected PR checks remain separately governed and are not counted as controlled invocations; this clause supplies no manual dispatch or bypass authority for them.

The verifier must independently retrieve original immutable artifacts and the provider-native original run, job, complete logs, exact actor/triggering actor/attempt/head and actual image/package entry evidence, materialization identity, source-verified and postimage-unchanged markers, terminal provider conclusion and all 169 uniquely identified control receipts plus the terminal record. The named control case/diagnostic schema, expected fixed manifest and deterministic adjudication must correspond exactly; independently reconcile observed guard, terminal reason, phase, counters, canary suppression and expected synthetic outcomes, D30 contradictory-success rejection, D33 clean outcome and D34 missing/duplicate/unknown/contradictory evidence handling. Require 169/169 CONTROL_PASS, all 34 families represented, zero actual substantive tests executed, zero actual host prohibited operations, validated CONTROL_PASS terminal with exact wrapper identity and compliant provider terminal/expiry. A controlled expected synthetic rejection is not a mechanism failure, but missing, duplicate, malformed, late, contradictory, unverified or incorrect evidence, any actual breach, unexpected dependency or identity discrepancy, provider failure/cancellation, or incomplete case/terminal record rejects this attempt. Provider success alone is insufficient. A separated eligible nonauthor reviewer under the existing Independent technical review section may perform documentary and controlled-evidence verification; record original evidence access, limits and actual independent adjudication. Retain final binding SENTINEL functional adjudication for any future separately authorized 29-test substantive verification. The first attempted controlled invocation irrevocably consumes the new single-use authority; only its expressly authorized evidence retrieval, cancellation if necessary and terminal reconciliation may continue under the applicable finite closure schedule. No retries, automatic operational progression, general SEC-003 or RUNTIME-001 qualification, other workload admission, altered product logic, protected-image transmission, new expenditure or additional authority. Existing 29-test behavioral verification remains NOT RUN and requires its own exact independent admission and explicit owner authorization. All existing holds and prior consumed authorities remain unchanged.

### Collection Intelligence — D03-03 corrected diagnostic controlled-verification successor

For the distinct diagnostic controlled-verification lane above only, retain original failed run 53042524894, job 164245172342, its six individual CONTROL_PASS receipts, first failed D03-03 DIAGNOSTIC_MISMATCH, and permanently consumed invocation authority. The independently accepted source-only D03-03 correction substitutes the controller of 79,986 UTF-8 bytes, SHA-256 41db5e802470193505d42a3ca130be06f75934fcfa783424c8b01624afd0a7d5, Git blob 55f839122c4ed86f89d48e55b7e66694b4c3dd51, for the former 79,864-byte controller; and the dormant .github/workflows/collection-intelligence-diagnostic-controlled-verification.yml of 127,953 UTF-8 bytes, SHA-256 a948b71753716102d0f951babd6cd9dfc85cedd1038136be1682d60b716cd989, Git blob f6ee3add37a128f25945618676aa31f125774c9a, for the former 127,782-byte dormant workflow. The exact same manifest, wrapper, original guard expressions, substantive-test identities and acceptance criteria remain binding. The only semantic source delta is synthetic fixture construction and fault injection: supply the top-level sys.dont_write_bytecode default True, set that top-level attribute False for D03-03 only, and preserve the isolated/no_site nested flag targets. Retain the independent exact source correction and scoped documentary E1 acceptance; neither establishes runtime qualification or behavioral success. The historical controller, dormant workflow and published bound workflow remain rejected historical invocation identities, not eligible alternatives.

Permit consideration of exactly one distinct prospective owner-controlled attempt of the corrected controller only under all the existing diagnostic controlled-verification lane predicates, after independent exact-text review, separate explicit Governor protected adoption, independent effective adoption, fresh independently accepted three-value admission binding, separate protected publication of the corrected workflow at the same path with independent final-diff and effective-publication confirmation, a frozen independently accepted finite supporting-operation schedule, current eligibility and separate explicit single-use Governor start authorization with independent invocation approval before dispatch. No authority is restored, reused or granted for execution by this source identity substitution alone. The first attempted new invocation irrevocably consumes its own separately granted authority, with no retry, rerun, fallback, renewal, automatic progression or general runtime qualification. Require all 169 unique CONTROL_PASS receipts across all 34 families anew; retained six historical successes are evidence, not credits toward this acceptance. All previously adopted finite action, data, resource, time, protected-information, independent original-evidence, terminal adjudication and fail-closed requirements remain unchanged. Retain SEC-003 OPEN, RUNTIME-001 NO-GO, E8 separation, Career Priority Zero, FLYWHEEL, EFF-EVAL-001 and all other binding holds; no actual substantive tests authorized, final binding SENTINEL substantive functional adjudication remains mandatory.

### Collection Intelligence — diagnostic-only substantive verification successor

For the existing trusted synthetic functional-verification lane and exact E1 exposure-removal source successor only, retain historical failed substantive run 52915068838, job 163821474622, its completed admission, 19 materialization steps, ordered patches and seven source-postimage integrity evidence, generic behavioral rejection, unknown actual executed count and zero independently verified successful tests. Retain historical diagnostic control failure 53042524894 and independently accepted corrected diagnostic-control run 53049354460, job 164267636192, 169/169 CONTROL_PASS across all 34 families with zero actual product tests and zero host prohibited operations in the validated terminal. All historical start authorities remain permanently consumed. Substitute the independently accepted diagnostic-only dormant substantive workflow .github/workflows/collection-intelligence-focused-verification.yml of 341,748 UTF-8 bytes, SHA-256 1944d9cced0cc8592ede8315771d154a3d11d4c920a55b8a85bcf8bf5e2be5c0, Git blob 10cb39a452f4cf3ae7adc527ecc473b3164dc47e, for the former 335,104-byte dormant substantive workflow. Its exact de-indented diagnostic wrapper is 17,205 UTF-8 bytes, SHA-256 68d9db8262a50b1d3bc832ff8c255d4a66514c82aa9508dadf34b4f607e2f579, Git blob 0310bdf92cd9897406da1d50d2c4ba3a2d2b9c4f, the same wrapper independently exercised by the accepted controlled-verification mechanism. Preserve the previously accepted seven pinned public-source preimages, two ordered patches (8,525 plus 1,602 bytes; combined 10,127 bytes SHA-256 468891b762ea75b63833b1daab2b010ff0af431d0484ef0872d046454ceb0a4a), all seven postimages, all original security checks, unchanged product implementation and all 29 exact substantive test identities, inputs and assertions. Diagnostic receipt observation is not a substitute for primary behavioral evidence. Neither controlled-verification success nor documentary source acceptance establishes substantive correctness or general runtime qualification.

Permit consideration of exactly one distinct prospective owner-operated functional-verification attempt of this exact diagnostic-only substantive successor, only following independent exact governing-text review, explicit Governor residual-risk acceptance and protected adoption, independent effective adoption, fresh independently accepted three-value binding, separately owner-authorized protected replacement/publication with independent exact final-diff and effective-publication confirmation, a separately accepted finite supporting-operation schedule, current eligible standard public GitHub-hosted Ubuntu 24.04 x64 provider/interpreter/package identity and scoped security evidence, and separate explicit Governor single-use start authorization with independent invocation approval before dispatch. No execution authority is granted by this identity substitution alone. Retain the previously adopted trusted-runtime basis, existing source materialization and per-step/aggregate/job limits (ten-minute job, one-minute entry, four-minute fail-closed aggregate materialization, three-minute substantive test step), no job-initiated source networking, no successful TLS-module import, no recursive Python directory cleanup, no private inputs, credentials, extra jobs, dependency installation, retries, reruns, fallback, renewal, general runtime/security qualification or automatic progression. The three values may be bound only once under exact independently accepted fresh correspondence; actual entry must occur no later than absolute owner-authorized UTC expiry minus 900 seconds, complete and reconcile before expiry. Retain existing provider-managed residual limitations; no claim of physical containment, complete native-library qualification, machine-seconds or account-wide enforced spending ceiling.

For this exact prospective attempt only, use the existing risk-proportionate native evidence and finite supporting-operation accounting approach: freeze before start exact repository, main, workflow ID/path, admitted identities, owner, coordinator, eligible independent reviewer and final SENTINEL adjudicator, one current identity/billing/eligibility reconciliation per participant, one exact binding/publication verification per participant, one owner dispatch, at most one attributable owner cancellation if needed; coordinator and independent verifier each may use up to six read-only run/job/status observations, one complete original decoded job-log retrieval bounded to 4 MiB, and one inert reconciliation of the frozen permitted records. Designate SENTINEL as final independent substantive adjudicator with independent original-evidence access; if SENTINEL is a separate evidence-retrieving participant, the same six observations/one complete original decoded log at most 4 MiB/one inert reconciliation limits apply only when explicitly named and accepted in the prospective schedule. No raw exception or protected data disclosure, arbitrary follow-on operation or automatic retry; oversized, missing, contradictory, late, incomplete or independently unverifiable evidence rejects. These procedural limits and observed provider time are not machine-resource reservations or preventive byte ceilings. Preserve actual historical and newly authorized lifetime accounting. Require independent original invocation identity, actual entry image and all four package revisions, full 19 materialization steps, exact ordered patch and seven postimage checks, unchanged post-execution source integrity, exact fixed primary behavioral receipt with 29 specified tests selected, executed and passed, no failures, errors, skips, expected failures, unexpected successes, prohibited operations or unexpected import origins, compliant provider terminal, and no contradictory observed guard or diagnostic. A primary PASS accompanied by a recorded guard or other contradictory diagnostic is FAIL CLOSED (D30); missing or unverifiable primary/terminal evidence grants no acceptance credit. Independently reconcile any emitted allowlisted supplemental diagnostic with actual progress, preserving unknown versus observed zero. Final binding SENTINEL substantive functional adjudication is mandatory. First attempted invocation permanently consumes its own new authority, with only expressly bounded evidence/cancellation/closure thereafter. Preserve SEC-003 OPEN, RUNTIME-001 NO-GO, E8 separation, Career Priority Zero, FLYWHEEL, EFF-EVAL-001 and all binding holds. No other workload or process is admitted.

### Collection Intelligence — bounded import-origin observation only

Retain substantive run 53057682079, job 164294787643, final binding SENTINEL FAIL CLOSED with exact unknown-origin post-import-origin guard and zero product test progress; retain actual admission, materialization, patch and seven source-postimage integrity and separately accepted 169/169 controlled verification. All historical authority remains permanently consumed. The CPython 3.12.3 source-supported typing.io/typing.re hypothesis is not an established runtime identity. Solely for one distinct diagnostic-only prospective attempt, bind the independently STATIC and scoped documentary E1 accepted dormant workflow .github/workflows/collection-intelligence-focused-verification.yml of 345,506 UTF-8 bytes, SHA-256 f8c08309f4ec82c92259ba7202f619ecdc47b453896d522b826912d6d05a0b7f, Git blob 4e4729184a72292be8e975b85f44fc59b4041bd8; exact de-indented diagnostic-only wrapper 20,342 UTF-8 bytes, SHA-256 40cf58ea4401857c369b36480f882f81292aa524a885037f3f6cdf36bd243354, Git blob 13351e4c7c21e98756cc54c52d941ca5bd4cfdc8. The prior substantive workflow and wrapper identities retain their original historical dispositions; this is not a substantive retry, replacement of accepted product source/tests, exemption or operational admission. Preserve the same seven pinned public-source preimages/postimages, exact ordered patches, 19 materializations, all 21 original guard expressions, imports, all 29 substantive identifiers and original product logic. The diagnostic-only path terminates before discovery regardless of outcome; zero actual product tests may execute. No security guard, host import, TLS, forbidden operation, source integrity or fail-closed behavior is waived. Preserve the prior substantive acceptance and final SENTINEL functional adjudication requirements separately.

Permit consideration of exactly one new owner-operated native GitHub Actions diagnostic-only invocation under the existing restricted Collection Intelligence provider-managed trusted-runtime basis, only after independent exact-text and targeted delta acceptance, explicit Governor acceptance of the disclosed workload-specific residual risks, separate protected adoption and independent effective adoption, fresh three-value binding and current workload eligibility independently accepted, separate protected publication at the exact path with independent final diff/effective publication, exact independently accepted finite supporting-operation schedule, separate explicit single-use owner authorization and independent invocation approval before dispatch. No start authority is granted by this prospective identity provision alone. Use one standard public ubuntu-24.04 x64 provider job, attempt 1, actor/triggering actor adamo-sys on exact accepted main, empty permissions, ten-minute configured job timeout, one-minute entry, four-minute aggregate materialization deadline, bounded existing 19 source chunks/ordered patches/pre-post checks and three-minute diagnostic step. No network/TLS application access, source networking, recursive Python directory cleanup, third-party install, private input, credentials, additional job, retry/rerun/fallback/renewal or scope expansion. Actual allocated image/interpreter/four Python package revisions must match fresh independent binding, entry no later than absolute owner-authorized expiry minus 900 seconds, completion and closure before expiry. Retain known/proportionately accepted residual provider/native/egress/teardown and resource-accounting limitations; no general qualification or hard computation/account-wide spending cap inferred.

Retain the existing fixed diagnostic and rejection semantics. On first actual unknown-origin guard only, the diagnostic-only wrapper may emit one supplemental CA107_ORIGIN_FAULT_V1 ASCII receipt, no more than 393 bytes including LF, with fixed candidate typing.io, typing.re or OTHER, missing/explicit-none spec state, bounded booleans for exact module/parent, registry alias/metaclass/sibling identity and previously observed parent origin, fixed phase/guard. No raw arbitrary names, paths, exception values, environment, credentials, protected information, spec fabrication, namespace eviction or origin exemption. Independently accept source-observational delta and targeted coverage; reuse unchanged 169/169 controlled evidence without recompiling/reexecuting unaffected checks. Require actual original provider invocation/entry/all 19 materializations/ordered patch and seven source-postimage markers, unchanged postimage, exactly one valid supplemental record matching original first-guard unknown-origin/post-import-origin and existing supplemental diagnostic with observed zero started/executed/stop/success, selected null, wrapper exit 1, no substantive primary receipt and compliant fail-closed provider terminal before expiry. A valid fixed candidate/identity receipt may establish precise runtime observation subject to independent original-evidence adjudication; parent origin/alias indicators are not general proof of trust and do not authorize exemption. OTHER, absent/ambiguous/contradictory/overbound record, no post-import guard, wrong predicate/phase, unexpected identity/control violation, incomplete/late evidence or any actual product tests yields inconclusive or fail-closed diagnostic disposition, no substantive acceptance, no automatic second attempt or remediation. A provider red terminal is expected for the bounded diagnostic stop, not itself diagnostic acceptance.

Solely for this exact attempt retain the existing provider-native supporting-operation accounting approach: freeze exact owner/coordinator/eligible nonauthor verifier, repository/main/workflow ID/path/source identities, explicit expiry; one current identity/billing/eligibility reconciliation and one exact binding/publication verification per participant, one owner dispatch, at most one attributable owner cancellation, coordinator and verifier each up to six read-only run/job/status observations, one complete original decoded job log at most 4 MiB and one inert reconciliation of frozen permitted records. No extra participant or evidence retrieval outside accepted scope, no raw protected output, no automatic retry. Procedural action/data limits and observed provider duration, not enforced machine-seconds or preventive download/account-wide caps. Independent attributable nonauthor reviewer may adjudicate this diagnostic-only evidence under existing Independent technical review; final binding SENTINEL substantive functional adjudication remains separate and mandatory for any future approved 29-test attempt. First attempted invocation permanently consumes its own authority; only expressly permitted bounded cancellation/evidence/closure thereafter. Preserve all historical accounting, SEC-003 OPEN, RUNTIME-001 NO-GO, E8 separation, Career Priority Zero, FLYWHEEL, EFF-EVAL-001 and all binding holds. No other workload, waiver or invocation is authorized.

### Collection Intelligence — bounded typing-alias provenance controlled verification

Retain independent diagnostic-evidence PASS for run 53065304380, job 164319804347: actual first unknown-origin/post-import-origin registry entry typing.io with missing specification, verified parent/module and alias/metaclass evidence, 379-byte bounded supplemental receipt, zero actual product tests and compliant fail-closed terminal. This does not establish typing.re's own actual specification state, product behavior, downstream installed-source identity or a security exemption. Retain prior independent 169/169 diagnostic-control run 53049354460, job 164267636192 and all historical consumed start authorities. For the distinct provenance-control lane alone, bind the exact independently accepted corrected wrapper 21,414 UTF-8 bytes SHA-256 2946c78b094ed7a0c788381cda4b2f8849befa21f0e78c7fc652c710ce60ee1f Git blob 2106b2e9aa440b41354f7ffe2cd964c5e6d7f605, exact inline 84-vector manifest 8,684 ASCII bytes SHA-256 e776725d3fb1e9f5cb374037a10d9ecda26b3a0770a5aab913646a0f252fac8f Git blob 16e7b58aacb797c7fe162dfcefb016c6ec34faa7, controller 50,747 UTF-8 bytes SHA-256 694115fd2be58ff80a6fa24bb50ef4742a386a6d9049f8f6773e535f5e0a36ed Git blob dde4e8176c96bc7b123ce79d0cef138aa0c2f1ed, and dormant .github/workflows/collection-intelligence-diagnostic-controlled-verification.yml 82,683 UTF-8 bytes SHA-256 2dcf03b087a9dd6aebc1b04d18877806dd635da1b0580ed5c78e17061f4ef3bd Git blob c96d8db0cc9061a7af470a70f6f4c4cce0943788. The separately accepted corrected substantive dormant candidate 346,787 UTF-8 bytes SHA-256 c6e5015bfa83a2079072e4ae6f3405a8a565092d4f483ec9e203f014bff5d6cf Git blob 4c5d08efd92531672e3484e39415b8443127e545 retains source-only status; no substantive adoption or invocation is authorized by this clause. All 21 original guard expressions, 29 substantive test identities and product implementation are preserved; no broad alias exemption or fabricated module specification.

For this exact workload alone, reuse the existing single-use diagnostic controlled-verification provider-managed assurance and finite supporting-operation requirements except the exact identities, workload, evidence and limits explicitly substituted here. Following independent exact-text review, explicit Governor residual-risk acceptance, protected adoption and effective-adoption confirmation, fresh independently accepted three-value admission binding, separate protected publication at the same controlled workflow path and independent final-diff/effective-publication confirmation, and separate single-use Governor start authorization plus independent invocation approval, permit consideration of one owner-operated manual dispatch on refs/heads/main at independently accepted exact published commit, actor and triggering actor adamo-sys, attempt 1, one standard public GitHub-hosted ubuntu-24.04 x64 disposable job, empty permissions, configured ten-minute job timeout, one-minute entry, six fixed controller chunks at most one minute each with cumulative 240-second fail-closed materialization deadline, controller step three minutes and bounded child timeout 120 seconds with one-second kill-after. No checkout, install, job-initiated network/source retrieval, cache, artifact upload, credentials, private input, OIDC, write-capable repository token, extra job, retries, fallback or expenditure. Exact controller may compile the accepted wrapper once inside this separately admitted future invocation, execute wrapper top level once in a non-main namespace, use its actual finder and registry scan for provider stdlib typing, and perform only the 84 frozen controls across 24 families with isolated synthetic fixture namespaces and bounded original guard observation. No actual product source materialization, product import, candidate main, test discovery, test suite invocation or actual substantive tests; synthetic D30 evidence is not product output. Require real-provider typing.io and typing.re provenance separately, each covering its own exact resolver/loader/parent/class/metaclass, missing effective specification, registry alias and member identity; no association-based acceptance. Retain actual TLS exclusion, prohibited-operation audit, fail-closed origin checks, source pre/postimage and protected-information suppression. Synthetic normal parent specification objects are fixture-only; never fabricate or assign a specification to an actual alias. At most 84 uniquely named case receipts and one terminal, each at most 512 ASCII bytes including LF, aggregate at most 43,520 ASCII bytes (separate fixed shell/provider and public source echo); each capture stream at most 32,768 characters, no arbitrary raw output/exception values. On failure require bounded attributable fixed case/setup, guard/phase/site and alias-local ordinal if applicable, no stale synthetic case or nonalias ordinal; no raw module/path/canary disclosure.

Bind only the three UNBOUND admission values in the frozen workflow using current independent published runner image, intended system interpreter and all four applicable Python package revisions and a fresh absolute UTC expiry; reverse substitution must recover exact dormant bytes, all other content unchanged. Confirm current billing as standard public hosted C$0 and independently accepted scoped documentary E1 applicability before publication/start. Actual allocated image and package revisions, system interpreter, isolated startup and host boundary checks must match; entry no later than expiry minus 900 seconds, completion and closure before expiry, no expiry reuse/automatic renewal/substitution. Retain disclosed provider trust, native installed-code correspondence limitation, egress/teardown, exact queue/processor/machine-second and resource-accounting limits; procedural controls, not adversarial containment, guaranteed account-wide spending or computational cap, or general security qualification. A concrete attempt-specific schedule shall name Adam as owner, MegaDot coordinator and attributable eligible nonauthor verifier, exact repo/main/workflow ID/path/source and expiry; one current identity/billing/eligibility reconciliation and one exact binding/publication verification per participant, one owner dispatch, at most one attributable cancellation request, coordinator/verifier each up to six read-only run/job/status observations, one original complete decoded job log at most 4 MiB and one inert reconciliation; no extra participant or evidence acquisition outside this finite scope.

Independently retrieve native original run/job/log, exact actor/trigger/attempt/head and entry image/package evidence, exact six materializations, source-verified and postimage-unchanged markers, complete unique 84 case receipts plus one terminal. Reconcile each manifest case, actual phase/guard/site/ordinal and expected outcomes, P01 and P02 separate real-provider positive provenance, adverse historical identity and effective-spec tests, ordinary/TLS/audit fail-closed paths and D30 contradictory-success rejection. Require 84/84 CONTROL_PASS across 24 families, valid terminal exact wrapper identity, zero product tests and host prohibited operations, no incorrect/missing/duplicate/malformed/late/contradictory data or protected disclosure, provider terminal success and closure before expiry. Provider success alone grants no acceptance; any material mismatch, incomplete evidence, unexpected dependency, provider failure/cancellation or actual prohibited operation rejects this attempt. Eligible attributable separated nonauthor under existing Independent technical review may independently adjudicate the documentary/control evidence. First attempted invocation irrevocably consumes its own separately granted authority; no retry, rerun, automatic progression, remediation, exemption, additional workload, spending or renewed historical authority. Any future corrected substantive behavioral attempt requires separate governing identity adoption, fresh admission, protected publication, single-use Governor authorization and final binding SENTINEL adjudication. Preserve SEC-003 OPEN, RUNTIME-001 NO-GO, E8 separation, Career Priority Zero, FLYWHEEL, EFF-EVAL-001, all other binding holds and C$10 unspent.

### Collection Intelligence — provenance-aware substantive verification successor

For the existing trusted synthetic functional-verification lane and exact E1 exposure-removal source successor only, retain independent final FAIL CLOSED of substantive run 53057682079, job 164294787643: original invocation and entry, all 19 materializations, ordered patches and seven source postimages, exact first unknown-origin/post-import-origin guard, zero actual substantive tests and unchanged post-execution source integrity. Retain distinct import-origin observation run 53065304380/job 164319804347 independently accepted diagnostic-evidence PASS for the first offending typing.io registry alias with missing specification, and historical diagnostic-control 169/169 run 53049354460/job 164267636192. Retain binding independent controlled-evidence PASS of provenance-control run 53073401108/job 164345921223: all 84/84 actual controls across 24 families, exact manifest correspondence, separately actual typing.io and typing.re missing effective specifications, exact resolver/parent/metaclass provenance and registry alias evidence, adverse provenance/history/effective-spec/TLS/audit and D30 contradictory-success controls, six chunk materialization and source-integrity checks, zero actual product tests and zero host prohibited operations. All historical start authorities are permanently consumed. This establishes scoped controlled compatibility, not actual substantive test success, exact installed-source hash, general runtime qualification or a broad import exemption.

Substitute solely the independently accepted provenance-aware substantive dormant workflow .github/workflows/collection-intelligence-focused-verification.yml of 346,787 UTF-8 bytes, SHA-256 c6e5015bfa83a2079072e4ae6f3405a8a565092d4f483ec9e203f014bff5d6cf, Git blob 4c5d08efd92531672e3484e39415b8443127e545, and its de-indented exact wrapper of 21,414 UTF-8 bytes, SHA-256 2946c78b094ed7a0c788381cda4b2f8849befa21f0e78c7fc652c710ce60ee1f, Git blob 2106b2e9aa440b41354f7ffe2cd964c5e6d7f605, for the prior substantive dormant identity above (341,748 bytes, SHA-256 1944d9cced0cc8592ede8315771d154a3d11d4c920a55b8a85bcf8bf5e2be5c0). The intervening bounded import-origin diagnostic-only workflow is a consumed historical identity, not a current alternative. Preserve exact previously accepted seven public-source preimages, two ordered patches (8,525 plus 1,602 bytes, combined 10,127 bytes SHA-256 468891b762ea75b63833b1daab2b010ff0af431d0484ef0872d046454ceb0a4a), all seven source postimages, 19 materialization steps, original TLS exclusion, prohibited-operation audit, all 21 original guard expressions, 29 exact substantive test identities, inputs, assertions and product implementation. Only the independently accepted wrapper provenance delta is substituted; preserve diagnostic progress observation and exact primary behavioral receipt. For each of the two exact string registry aliases typing.io and typing.re independently require captured exact parent resolver specification and loader, standard-library typing.py origin, actual parent/alias/class/metaclass/registry/export identity, missing effective specification rather than explicit None, and retained identities across scans. The fixed evidence label stdlib:typing.py (registry-alias) is an explicitly distinguished verified parent provenance, not a fabricated alias specification. Reject unexpected, mismatched, nonexact or replaced entries fail closed. No broader exemption, spec fabrication, sibling-association acceptance, new imports, source/product change, guard removal or weakening. Reuse the independent historical 169 and corrective 84 control results; no repeat controlled execution is required by this identity substitution.

Permit consideration of exactly one distinct prospective owner-operated functional verification of this exact substantive successor only under all previously adopted trusted-runtime, E1 exposure-removal and diagnostic substantive lane conditions except the exact identity/provenance delta substituted here. Require independent exact governing-text review, explicitly owner-accepted disclosed pilot-specific residual risks, protected adoption and effective-adoption confirmation, fresh independently accepted exact three-value admission binding, separately owner-authorized protected replacement/publication at the focused workflow path, independent exact final-diff and effective-publication confirmation, independently accepted finite supporting-operation schedule, current eligible public standard GitHub-hosted ubuntu-24.04 x64 identity and scoped security evidence, and separate explicit Governor single-use start authorization with independent invocation approval before manual dispatch by adamo-sys on exact refs/heads/main (actor and trigger, attempt1). No authority is granted for execution by this clause alone. Preserve exact existing 10-minute job, 1-minute entry, 240-second cumulative fail-closed materialization and 3-minute substantive step, original frozen host/interpreter/entry, no job-initiated source networking, successful TLS import, private input, credentials, extra jobs, checkout, dependency installation, recursive Python directory cleanup, retries, reruns, fallback, renewal, automatic progression or other workload. Bind only the three fresh values once with exact reverse correspondence and all other workflow bytes unchanged; actual allocated image, four package revisions, system interpreter and isolated startup must match. Actual entry at most expiry minus 900 seconds; completion and independent closure before fresh absolute UTC expiry. Retain provider trust, incomplete installed/native correspondence, provider egress/teardown, queue and machine-resource/accounting limitations; no general security qualification, hard spending/computation ceiling or adversarial containment.

Freeze exact repository/main/workflow ID/path and admitted identities, owner, MegaDot coordinator, eligible independent verifier and final binding SENTINEL adjudicator, original native evidence access and finite participant/action/data schedule pursuant to the adopted substantive provision: one current identity/billing/eligibility reconciliation and one exact binding/publication verification each, one owner dispatch, maximum one attributable owner cancellation, each named evidence-retrieving coordinator/verifier/SENTINEL at most six read-only run/job/status observations, one complete original decoded log at most 4 MiB, one inert reconciliation, no extra participant or arbitrary raw protected information. Actual provider duration retained separately from unknown physical machine-resource consumption. Require exact original invocation/entry/all 19 materialization steps/ordered patches/seven pre-postimage correspondence and unchanged post-execution source integrity, fixed primary behavioral receipt with precisely 29 selected, started, executed and passed, zero failures/errors/skips/expected failures/unexpected successes/prohibited operations and no unexpected origin, exact allowed verified alias evidence if present, compliant provider terminal; no contradictory guard or diagnostic. Primary PASS with observed guard or contradictory diagnostic is FAIL CLOSED (D30), missing/oversized/late/ambiguous or independently unverifiable evidence grants no acceptance credit. Any emitted bounded diagnostic must reconcile exact phase/guard/progress, distinguishing unknown versus zero. Final binding SENTINEL adjudication from independent original evidence mandatory. First attempted new invocation consumes its own authority permanently, only expressly bounded evidence/cancellation/closure thereafter. No automatic retention of functional improvement, further execution, exemption, promotion, downstream admission or other action. Preserve SEC-003 OPEN, RUNTIME-001 NO-GO, E8 separation, Career Priority Zero, FLYWHEEL, EFF-EVAL-001, historical holds and C$10 unspent.

### Collection Intelligence — E6-A single-use read-only target preflight

Retain canonical sequences 20–25 at https://chatgpt.com/space/page_d6d105b64e988191a551d23002510bda, including the exact sequence-20 source composition and 36-case ledger, sequence-22 signed metadata, sequence-23 eight inert artifacts and independent sequence-25 STATIC PASS. For this named ordinary trusted Tier 1 observational workload alone bind the exact dormant .github/workflows/collection-intelligence-e6a-target-preflight.yml, 21,449 UTF-8 bytes SHA-256 fa92653f08d01736f8b4cad75218c1b20a2c82a281c23f59c1cb585ace1f7f9e Git blob a263e6c2eaccd9d3230b03e02a584534dedac70d. Its six authenticated metadata projections, 25-entry signed reference closure and two wheel identities are fixed; no package payloads or product sources are included. This distinct preflight measures the actual existing target before any provisioning decision; it neither admits the interpreter or package closure nor reuses or renews historical consumed runtime authority.

Subject to independent exact-text and scope acceptance, explicit Governor acceptance of the disclosed pilot-specific limitations, protected adoption and independent effective-adoption confirmation, fresh independent actual admission binding and separate protected publication with exact final-diff and effective-publication acceptance, permit consideration of exactly one separately authorized owner-operated workflow_dispatch by adamo-sys (actor and triggering actor, attempt 1) on independently accepted exact published refs/heads/main, one standard public GitHub-hosted Ubuntu 24.04 x64 disposable job, permissions empty, no checkout, one ten-minute job limit and eight-minute observation step. No retries, reruns, substitutions, fallback, matrices, fan-out, package acquisition, installation, sudo, maintainer-script or trigger execution, interpreter invocation, compilation, product tests, network/source retrieval, cache, artifact upload, credential access, private inputs, repository write or additional workload. Only the accepted shell and existing provider-installed observation tools may read local dpkg status/inventory/relationships and relevant outgoing script, trigger, hook and configuration identities and preliminary loader/ELF file evidence; write bounded scratch evidence and run the isolated APT simulation only (simulate, no-download, no-remove, only-upgrade, six authenticated metadata records and copied status, empty remote sources and no applied action). No upgrade, removal or additional required package is authorized. No raw provider output or unrelated protected data may be published; fixed labels and encoded public-safe receipt only.

The adopted hosted Tier 1 profile and prospective resource-accounting provisions are applied by outcome for this exact observation. For C1 trust the standard provider VM, service and installed observation utilities/OS, not candidate interpreter, untrusted package execution or hostile-code containment. C2 bind exact source, actors, published identities, one provider job and finite supporting schedule below; retain historical counters without resetting or claiming headroom. C3 no application/audit execution occurs; separate attributable nonauthor independently obtains original records, hashes and reconciles results. C4 ten-minute configured job, eight-minute step, fixed bounded tool/solver calls and expiry; late, incomplete or cancelled cannot pass. C5 disposable non-elevated runner, no checkout/private material/credentials or job-initiated acquisition; no claim of adversarial egress or privileged-compromise resistance. C6 distinguish metadata, observation, solver proposal, actual installation, loaded closure, qualification and behavior. C7 reject missing, unapproved, inconsistent or adverse required evidence without retry. C8 independently review original bounded receipt and provider terminal status; terminal alone insufficient. C9 exact identities, actual installed inventory, outward relationships and scripts, separate decoded section sizes/digests and before/after status hashes, preserve bounded evidence. C10 immutable embedded inputs, scratch-only writes, sterile APT config and no applied dependency action. C11 preserve observed failures, cancellation and incomplete evidence, no repair or inferred teardown. C12 review exact finite guard and solver-delta design and actual negative/positive receipt evidence; no general qualification or actual application tests implied. For adopted provisioning sections 3–12, archive extraction, acquisition, package installation, installed-to-audited application/audit correspondence, application dependency negative execution and separate application/audit runtime environments are not performed or accepted in this observational stage. Retain them as indispensable where applicable to subsequent provisioning/qualification; no reuse of other-lane exceptions or waiver of substantive security outcomes.

For the named preflight only, substitute the pre-operation complete candidate-interpreter/bootstrap and runtime-installed-to-audited evidence with independently reviewed provider-managed observation-tool trust, public source/repository/image identity, scoped static relevance and exact frozen observation inputs; actual target identities and unresolved predicates are the outputs, not assumed PASS prerequisites. Substitute the exact one-job configured timeout and bounded supporting schedule for this preflight's all-participant enforced computational reservations and historical cumulative-headroom proof, subject to explicit prospective Governor residual-risk acceptance. Disclose that provider image metadata does not attest actual package revisions or every observation-tool binary, nor guarantee precise resource/queue timing, physical teardown, egress containment or underlying service machine consumption. No hard aggregate processor or account-wide financial cap is claimed. Scope is read-only trusted public-provider observation, not package installation, execution of candidate inputs, Tier 2/R2 or general qualification; no acceptance of a known materially reachable unmitigated security exposure in later workload is implied. Existing security findings, historical accounting, original native/Windows and E6-B/C/E7/E8 holds remain unchanged.

Bind only APPROVED_IMAGE_VERSION and APPROVED_EXPIRY_EPOCH; this prospective exact binding is image 20261129.29.1 (official actions/runner-images main 3d8475659fdb1dd8d916b36210cc758e3907ef73 inventory blob d8d8a04be2bed68f5856f7dcf4fe59bdb8a174bb) and expiry 1798869600 (January 2, 2027 06:00 UTC, latest eligible entry 05:45 UTC). Exact prospective bound identity 21,458 UTF-8 bytes SHA-256 975397380a0b994c744b877418c5c4e18b3cf44e9c939103848b369368846c2f Git blob 5271fee196de349eb638530cdd71fe0e389bc6d1; reverse substitution restores exact dormant bytes and everything else is unchanged. Current public standard hosted C$0 status and image eligibility must be reconciled independently before actual binding/publication and invocation. Prior support evidence of Python .17 is historical provider-image evidence, not actual target receipt or patched-interpreter eligibility. No preflight entry on changed image, expiry or identity, no automatic renewal or substitution; complete independent closure before expiry. Do not dispatch solely on prospective acceptance.

Freeze final published main, workflow ID/path/blob, the named owner Adam, MegaDot coordinator and one attributable eligible separated nonauthor verifier under Independent technical review, exact finite action and evidence schedule before start: each coordinator/verifier at most one current eligibility/identity/billing reconciliation (up to four read-only native current metadata requests, each at most 256 KiB, including failures), one exact published source verification (up to three native reads at most 256 KiB each), one owner manual dispatch and at most one owner cancellation if necessary, each evidence-retrieving coordinator/verifier up to six native run/job/status observations at most 256 KiB each, one original complete decoded GitHub job log at most 4 MiB and one inert reconciliation of that log and the accepted identities. Each coordinator/verifier at most 13 metadata reads plus one original log; aggregate at most 28 such reads (maximum 14.5 MiB), one owner dispatch and at most one cancellation; no retry or additional participant; at most one bounded documentary adjudication/receipt per verifier and one retention/readback per coordinator within 64 KiB each, in existing authorized canonical records. All access limited to the exact public repository/provider inventory and original native records for this lane. Fixed section labels, raw aggregate 1 MiB and encoded receipt ceiling 2 MiB; decode inertly, independently verify per-section exact length/SHA-256, no raw source script bodies or credentials. Numeric interface and data limits where not provider-enforced are authorization/acceptance limits, not retroactive prevention; stop/reject oversize, incomplete, unapproved, unsafe, failed or unclassifiable work without extra retrieval. Preserve only approved public-safe bounded original evidence and its hashes in established custody; never execute, publish arbitrary decoded content or access unrelated data. Actual provider duration and administrative actions are recorded apart from unknown physical resource usage. No spend or paid service.

Independent terminal adjudication shall reconcile original run/job/log, exact invocation and actual image/architecture/entry, the complete unique bounded receipt (verified-inventory, reference-actual, baseline-differences, reverse, expected-delta, scripts, wheel-expected, optional, solver, native, status-before, status-after), exact per-section declarations, actual installed package/version evidence, outgoing identities/trigger/reverse-dependency/conflict findings, no-unapproved-delta solver plan, wheel identity expectations, preliminary native linkage evidence, unchanged dpkg status and provider terminal result. No actual package change, acquisition, candidate interpreter execution, script/trigger execution, compilation or product test is permitted. Require complete successful observation and no unresolved material target/admission discrepancy before any subsequent qualification can be proposed; missing, duplicate, malformed, contradictory, excessive, late or unverifiable evidence fails closed. A solver or reference mismatch, additional required package, unidentified native owner, unknown hook applicability or material security finding is a precise BLOCKED/FAIL disposition, not a demand to upgrade or authority to correct. Retain complete available failure evidence within original limits; no inferred loaded native correspondence or general runtime PASS. Existing 8/8 inert receipt and closed 29/29, 169/169 and 84/84 milestones remain unchanged; 36-case actual E6-A execution NOT RUN. First attempted invocation irrevocably consumes new single-use authority; only expressly bounded evidence/closure/cancellation thereafter, no automatic progression, retry, new investigation or renewal. Separate provisioning qualification, E6 execution, E7 integration, E8 collector acceptance and their independently reviewed authorities remain mandatory; SEC-003 OPEN, RUNTIME-001 NO-GO, E8 separation, Alternative B, Correction B unadopted, Career Priority Zero, FLYWHEEL, EFF-EVAL-001 and all binding holds remain intact. C$0 additional expenditure; C$10 remains unspent.

### E6-A preflight — one prospective pre-dispatch supporting allocation after rejected documentary reconciliation

Retain the complete sequence 32 FAIL CLOSED and sequence 33 GOVERNING ELIGIBILITY BLOCKED in https://chatgpt.com/space/page_d6d105b64e988191a551d23002510bda. The prior coordinator recursive-tree response was 382,317 bytes against the adopted 262,144-byte limit (120,173-byte overrun). Permanently reject that supporting allocation; no waiver, reinterpretation, reset, after-the-fact acceptance, borrowing or reuse. All historical accounting, prior acceptance evidence and original restrictions remain binding. No owner dispatch occurred; the original one-start authorization remains unconsumed but unavailable for dispatch until independently accepted prospective correspondence and new supporting reconciliation.

Solely for this exact uninvoked E6-A read-only preflight, after independent exact-text acceptance, explicit Governor prospective allocation approval, exclusive protected adoption and independent effective-adoption confirmation, authorize consideration of exactly one new finite pre-dispatch supporting allocation as a prospective exception to sequence 26's one-reconciliation/source-verification allocation and no supporting retry requirement and CONTRACT line 1289's no reusable allowance, only to the expressly stated extent. It is a distinct prospective allocation, not rehabilitation of the prior failed allocation. Preserve the original at-most-one owner-operated start, all terminal/cancellation/closure limits without replenishment, original 262,144-byte per-metadata-read limit and all substantive admission, security, output and runtime boundaries. Do not grant a second start, renewal, additional participant, increased per-read or aggregate per-allocation limits, additional package or product operation, or automatic execution. No further supporting allocation, retry, fallback or automatic progression follows even if this new allocation fails.

Bind the unchanged active workflow ID 476395283, .github/workflows/collection-intelligence-e6a-target-preflight.yml, 21,458 UTF-8 bytes SHA-256 975397380a0b994c744b877418c5c4e18b3cf44e9c939103848b369368846c2f Git blob 5271fee196de349eb638530cdd71fe0e389bc6d1; image 20261129.29.1 and expiry epoch 1798869600 (January 2, 2027 06:00 UTC, latest eligible entry 05:45 UTC) unchanged. The previously published main 6dc992249cfa2135390a18e9c4b37e3484de77c9 is historical after protected adoption; the only eligible replacement main is the actual independently accepted merge commit of the exclusive governing append implementing this exact provision, with exact authorized base/head, ordered parents and no other content delta. Independently verify the unchanged exact workflow path, blob, UTF-8 hash, registration, trigger and all governing and admission predicates at that new main, and absence of any prior invocation of this lane. Any intervening main or workflow change, missing correspondence, changed provider eligibility or expiry rejects; no substitution without authority. Reconcile the original unconsumed single-use owner authorization expressly to that exact successor main without renewal or expansion only after new prospective supporting reconciliation and independent invocation approval; no historical runtime authority is restored.

Before the new allocation begins, freeze named Adam owner, MegaDot coordinator and the existing attributable separated nonauthor verifier, exact accepted new main, workflow, provider and original expiry; reuse accepted original evidence. Each coordinator/verifier may make at most four exact current eligibility/identity/billing metadata reads and at most three exact published-source/dispatch-verification reads, including failures, each at most 262,144 UTF-8 response bytes. Select only prospectively bounded targeted mechanisms: exact main ref; exact active workflow ID; exact official runner-image main ref with unchanged previously accepted inventory blob (a changed ref blocks this allocation); exact repository visibility metadata solely for current standard public runner eligibility; exact single workflow file/blob at frozen main; one exact-head workflow_dispatch status request each for the prior published main and independently accepted successor main, each filtered by head and event with page size one; require total count zero or a single returned unrelated workflow with unambiguous evidence of no preflight dispatch, otherwise STOP. This permits no repository enumeration, recursive or nonrecursive tree discovery, broad history, arbitrary browsing, pagination, retries or extra retrieval. Use prior independent protected-adoption evidence for merge correspondence; if further necessary evidence cannot be obtained within limits, STOP. Before each request establish the precise endpoint, expected identity and conservative size boundary; choose only exact file/blob or specific workflow/main/provider eligibility metadata, never a broad listing. Actual oversize, uncertain size or identity, any prior dispatch, failed or unclassifiable request, missing essential evidence or excess count fails closed; do not retry or initiate another allocation. If server-side response limits are unavailable, document that authorization bounds are not physical prevention; use known bounded singleton or explicitly one-record endpoint and measure actual response, never select open-ended large output. No unrestricted checksum/compilation/runtime invocation.

The prior allocation and 120,173-byte excess remain separately recorded; the new pre-dispatch budget is at most seven native metadata/source reads per coordinator/verifier, at most fourteen total, at most 3.5 MiB aggregate (individual response ceiling unchanged), plus the existing bounded documentary disposition/retention under sequence 26. No new terminal observations/logs, cancellation or job reservation are granted: retain only the existing unused original closure allocation of six native run/job/status observations and one original complete decoded log at most 4 MiB per named coordinator/verifier, one original owner cancellation if necessary, one inert reconciliation and original finite expiry. Retain aggregate accounting including failed allocation and new authorized allocation separately; no historical headroom certified. No physical machine-resource assurance or actual installed qualification inferred. Require independent disposition on complete new supporting reconciliation, exact identities and authority before owner dispatch. A failed new allocation is terminal STOP, with permitted bounded failure record only; further allocations, retries, renewal, automatic progression or remediation are prohibited. First attempted manual invocation permanently consumes original unconsumed start; preserve original ten-minute job, eight-minute observation step, one-MiB raw/two-MiB encoded evidence caps and terminal independent adjudication before original expiry. No package acquisition, installation, candidate interpreter invocation, maintainer scripts/triggers, compilation, actual product tests, removals, unapproved dependency actions or runtime qualification. All 36 regression cases, both accepted patches, closed 29/29, 169/169 and 84/84 milestones, Alternative B, Correction B unadopted, SEC-003 OPEN, RUNTIME-001 NO-GO, E8 separation, Career Priority Zero, FLYWHEEL, EFF-EVAL-001, all separate qualification/E6/E7/E8 authorities and binding holds remain. C$0 additional expenditure; C$10 unspent.
