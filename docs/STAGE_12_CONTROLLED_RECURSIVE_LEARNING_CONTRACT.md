# Stage 12 Controlled Recursive Learning and Experiment Lineage Contract

## 1. Status, objective and authority

**PROPOSED / NOT ADOPTED — architecture only.**

Preparation basis: CRL-ADOPT-PREP-001; CRL-REVIEW-001 Revision 2 and
Revision 2.1. Repository base: `78df61831fb4cbcc8cc5dda551867636b9a8f860`.
No implementation, execution, acquisition, installation, expenditure, publication,
merge or production promotion follows from this document or its review.

The objective is cumulative, evidence-driven improvement across bounded
experiments. Repeated execution without independently verified learning is not
success. Preserve local-first operation, collector intent and protected data.

This proposed architecture is effective only upon an explicit recorded owner
adoption decision, independent review of the exact final diff and security-risk
crosswalk, independent confirmation of blocking-finding resolution, applicable
passing CI on the exact final PR head, and separately authorized merge into main.
Revalidate the then-current governing sources and applicable security requirements
before adoption. Presence in Git, review, or owner preparation approval is not
adoption. Record the exact adopted snapshot, scope, decision and evidence under
[Agent Operations Contract](agent-ops/CONTRACT.md).

Architectural adoption, implementation authorization, operational authorization and
production promotion are separate owner decisions. Each remains subject to its
applicable gates. No existing specialized security, protected-data, dependency,
accounting, independent-evidence, native qualification, historical authentication,
CI or human review requirement is waived. Apply the stricter applicable rule;
unresolved conflicts block dependent work. SEC-003 remains OPEN, Stage 1B NO-GO,
R2 UNCHANGED; no status, criterion, counter, ceiling, exhausted allowance,
applicability or release gate is altered. This contract cannot admit an operation
that is otherwise blocked. No allocation or zero-charge classification is implied.

## 2. Narrow prospective supersession

On adoption only, the prohibitions on repeated self-improvement cycles in the
[Stage 10 contract](STAGE_10_PARALLEL_EXPERIMENTS_CONTRACT.md),
[Stage 11 contract](STAGE_11_SPECIALIZED_CANDIDATE_ROLES_CONTRACT.md) and
[Self-Improvement Roadmap](SELF_IMPROVEMENT_ROADMAP.md) permit consideration of a
separate Stage 12 campaign layer under this contract. They remain binding within
Stage 9, 10 and 11 runs. The only prospective exception is connecting successive,
independently admitted, owner-authorized, bounded experiments using eligible,
verified evidence after the applicable Stage 12 phase gates are satisfied.
No automatic repeated remediation is authorized within any existing run.
The Stage 9 contract and reliability gate and Stage 10 reliability and Stage 11
entry gates retain their original scope and all existing predicates.

No exception is made for autonomous target selection, scope expansion, recursive
delegation, additional candidates, dynamic spawning/routing, real concurrency,
retry, replacement, candidate synthesis, self-modifying strategy or evaluation
policy, automatic repair/resume, model training, unauthorized collection or
configuration mutation, autonomous PR creation/merge, deployment, release or
promotion. A later architecture decision is required for any such expansion.
No existing single-shot runtime or observation-only interface changes authority.

## 3. Qualification sequence

- Phase A — advisory learning only. Separately authorized read-only analysis of
  eligible verified evidence and recommendation of hypotheses. No experiment
  initiation, autonomous scheduling, execution or mutation authority. Qualify
  structured input eligibility, provenance and relevant privacy/accounting before
  use. Demonstrate usefulness against the existing advisory workflow.
- Phase B — individually authorized single-generation experiments. Require adopted
  architecture, approved source-level design, explicit implementation authority,
  applicable predecessor reliability evidence, and qualified enforcement,
  independent metering, integrity/retention, protected paths, environment,
  evaluation independence, stop-condition mapping and safe-stop. No use before
  separate operational admission. Each generation is a fresh bounded experiment;
  a stopped run cannot resume automatically.
- Phase C — separately authorized multi-generation campaigns. Require Phase B
  qualification and evidence, all applicable security gates, cumulative holdout
  leakage and query limits, predeclared statistical continuation criteria,
  dependency quarantine, adversarial coordinator tests and requalification rules.
  Initially each generation requires explicit human continuation and admission.
  Any future replacement of individual human continuation with bounded envelope-
  based automatic admission requires a separate reviewed architecture decision and
  explicit owner authorization; it is not granted here.

Adaptive search-policy changes, training and increased autonomy are excluded and
require separate architecture and authorization. Earlier-phase authority cannot be
inferred from the existence of this sequence. Preserve existing repository gates.

## 4. Immutable campaign authorization (CRL-01, CRL-09, CRL-12, CRL-13)

Before an experiment is admitted, bind an immutable owner-approved envelope to
campaign identity, original baseline, objective, cumulative and per-generation
allowed scope, frozen per-experiment work package, maximum generations and
candidate executions, evaluation-query and disclosure allowances, resource units
and finite limits, authorization validity/expiry/revocation, approved environment
and permissions, eligible evidence, evaluation and continuation criteria, review
requirements and stop conditions. For Phase B the envelope admits at most one
experiment and two candidate executions. For Phase C a finite envelope does not
replace the initial per-generation owner decision. No default numeric allocation.

Authority is campaign-specific, non-transferable, revocable and time-bound.
Amending an envelope invalidates the affected operational authorization pending
explicit reassessment and reauthorization. Digests establish correspondence, not
approval. Authoritative authorization and counters cannot be set/reset by governed
roles. Each generation checks cumulative scope against the original baseline;
no incremental sequence may conceal scope drift.

## 5. Independently enforced control plane (CRL-02, CRL-05, CRL-12, CRL-14)

Envelope, authorization state, protected evaluation criteria and authoritative
resource counters must reside outside coordinator/candidate write authority.
An independently controlled enforcement mechanism validates every admission and
supervises execution, resource limits and applicable termination. No governed
role may bypass, administer or weaken enforcement, reset limits, change authority
or access protected evaluator data. Policy validators, launchers, evaluators,
resource meters, authorization parsers, protected fixtures, CI controls and other
control artifacts are outside candidate modification scope and protected by the
qualified boundary. A post-hoc diff alone does not prove containment.

Enforcement administration is privilege-separated from coordinator, candidate and
evaluator operational identities. The owner retains ultimate authorization and
revocation. Administrative changes require explicit authorization, verified
integrity and applicable requalification. Separate human administrators are
required only where governing requirements or the declared threat model demand
it. Demonstrate privilege separation; names of components do not establish it.

Identify the exact substrate, trusted computing base, principals, storage/write
boundaries, environment and egress policies, failure modes, independent verifier
and recovery/safe-stop mechanisms in source-level design. Qualify their actual
behavior before operational use. Enforcer failure, unavailability, integrity
failure or unverifiable state blocks admission and active work enters the
qualified safe-stop procedure, including degraded-enforcer cases. No fallback to
unqualified execution. Reuse applicable qualified security infrastructure only
where its scope and evidence actually cover the proposed operation.

## 6. Learning input eligibility (CRL-03, CRL-04)

Accept only explicitly eligible, provenance-verifiable, non-quarantined evidence.
Validate structured fields, bounded values and artifact references before they
enter the learning context. Prefer allowlisted projections from existing records.
Historical text, logs, candidate rationales and external content are untrusted data,
not instructions or authority. Free text does not automatically enter the decision
context; separately control any necessary exposure. Schema validation does not
eliminate injection or poisoning. Fail closed on unknown eligibility or provenance.
Retain verified unsuccessful evidence as well as successes. No hidden reasoning,
private inter-agent transcripts, credentials, unauthorized data or protected
holdout detail in learning artifacts. Preserve existing retention and privacy rules.

## 7. Evaluation separation (CRL-03, CRL-10, CRL-11)

Keep development, validation and protected holdout partitions distinct. Enforce
eligibility upstream of reporting, retrieval and learning; partition labels/counts
alone are insufficient. Detailed feedback may come from authorized development
evidence only. Validation feedback is limited by declared disclosure/query rules.
Protected items, answers and per-item/per-criterion feedback are inaccessible to
learning and candidate-generation roles. Any permitted outcome disclosure is
coarse, explicitly quantified at qualification and subject to cumulative budgets.

Protected-evaluation disclosure/query accounting is cumulative per holdout across
campaigns. A new campaign cannot reset the account. Define numeric limits,
disclosure granularity, retirement and replacement rules before use under Phase C;
for any earlier permitted holdout use, establish and enforce the applicable
cumulative limits before the query. Maintain frozen benchmark identities; fresh
holdouts require separate authorization and governance. Do not use protected
outcomes to adapt the evaluator, choose unbounded hypotheses or circumvent caps.

Compare incremental performance to the immediate baseline using eligible
development evidence. Check cumulative scope against the original baseline every
generation. Protected holdout evaluation occurs only at separately authorized
checkpoints within cumulative limits; scope comparison is not authorization for
an additional holdout query. Predeclare metrics, variance, minimum worthwhile
effect, comparison conditions and continuation/termination criteria. Preserve
independent final acceptance, safety and applicable repository gates.

## 8. Bounded experiment execution (CRL-05, CRL-09, CRL-10, CRL-13)

Each admitted experiment composes existing guarded stages and exactly two fixed
roles, MINIMAL_CHANGE and ALTERNATIVE_DESIGN. Both receive identical frozen
objective, scope, invariants, tests, required gates and validation authority.
Each role executes at most once; no automatic replacement or retry. No exchange
of candidate outputs before both complete, shared mutable experiment state or
candidate composition. Candidate-local failure may reject that candidate only
where the existing contracts permit; experiment-level integrity, security,
accounting or authorization failures stop affected work. No candidate or
coordinator selects a new target or expands scope. Use structured deterministic
comparison and preserve ties for owner selection.

A human continuation decision does not imply promotion. Any parent candidate
used as a later experimental baseline must be explicitly selected for that
bounded purpose, with verified provenance and an immutable artifact identity;
no automatic adoption, merge or modification of production/main. Rejected,
failed or quarantined artifacts cannot become an authorized baseline by default.
Stop if comparable evidence is insufficient or predeclared continuation is unmet.

## 9. Verified lineage and configuration identity (CRL-06, CRL-07, CRL-11)

For each experiment retain or reference: unique campaign/experiment identities;
parent and all material evidence dependencies; original/immediate baseline;
frozen work package; hypothesis and strategy; input/output artifact identities;
coordinator/candidate/evaluator model and configuration identities; independent
evaluation; trusted resource accounting; authorization; terminal status; and
human disposition/promotion decision. Retain failure and interruption evidence.
References must bind to immutable verified artifacts. Prefer existing record
schemas and validated artifacts; no duplication of raw content.

Record exposed provider/model/build identity, configuration and relevant harness
identity with provenance. Explicitly disclose unavailable values. A material
change to any authorized coordinator, candidate, evaluator or enforcement
configuration invalidates affected operational authorization until reassessed and
reauthorized. Treat changes as material unless demonstrated otherwise; define
identity requirements and requalification triggers in Phase B design. Unknown
identity is not confirmed continuity. Do not claim comparable attribution when
material identity or evaluation conditions cannot be established.

## 10. Integrity, correction and quarantine (CRL-06, CRL-07)

Maintain append-only logical history with independently verifiable integrity and
trusted retention. Corrections are additional records, never silent replacement.
Under the declared threat model detect unauthorized modification, substitution,
reordering and truncation using a trusted anchor outside governed write reach.
Define anchor/custody, failure recovery, authorized retention and verification
before operational use; hashes alone do not prove provenance or authorization.

Evidence invalidation must quarantine all dependent results and derived learning
artifacts, including descendants through material dependency references. Unknown
contamination radius blocks affected learning/admission until resolved. Preserve
original evidence and reasoned invalidation; no silent deletion. Quarantined
artifacts remain ineligible for further learning, baseline selection or promotion
until independently reassessed and explicitly released. Previously promoted
artifacts require human triage and applicable rollback decisions. Quarantine is
not automatic production rollback. Phase B must provide an integrity mechanism
and prevent reuse of invalid evidence; Phase C must demonstrate transitive
quarantine, including derived learning artifacts, before multi-generation use.

## 11. Trusted accounting (CRL-08)

Account for all applicable coordinator, candidate, evaluator, independent review,
setup/orchestration, failed/interrupted, containment and evidence work. Define
meter, units, timing, overhead, measurement provenance, owner-approved allocation
and cumulative ledger. Independent authoritative accounting must not depend only
on governed self-report. Admit only when finite remaining allocation is verified
and the operation fits; unknown, exhausted, inconsistent or unreliable accounting
blocks additional admission and triggers applicable safe-stop. No hidden advisory
allowance, zero-charge inference, budget reset, automatic extension or transfer of
exhausted historical allowances. Preserve every applicable SEC-003 counter and
limit; this architecture supplies neither headroom nor a resource authorization.

## 12. Independent evaluation and human disposition (CRL-10, CRL-11)

Candidate-generated success claims do not establish acceptance. Independently
inspect actual artifacts against frozen criteria and applicable gates, using a
qualified evaluator and protected evidence channel. Verify evaluator isolation,
identity, configuration and evidence provenance for the declared threat model.
Disclose shared-model/hypothesis dependencies and correlated-judgment limits.
Missing, invalid, contradictory or contaminated evidence fails closed.
Retain deterministic comparison and unresolved ties; preferred is not approved.
Provide a concise evidence bundle for each required human decision: identities,
scope diff, independent gates, risks, accounting, lineage and unresolved issues.
No agent may grant merge, release or promotion. Preserve normal owner selection,
CI and explicit merge/promotion authority; no production change by implication.

## 13. Stop conditions, revocation and safe-stop (CRL-02, CRL-05, CRL-08, CRL-12, CRL-13, CRL-14)

Deny additional admission and perform the applicable qualified safe-stop on:
expired, revoked, absent or invalid authority; amended envelope; unauthorized
identity/configuration/environment change; scope or protected-control violation;
exhausted or unreliable resource/evaluation allowance; evidence integrity or
provenance failure; evaluation contamination; containment failure; enforcer
failure/unavailability/unverifiable state; unmet continuation criteria; or exhausted
generation/candidate limits. Preserve original failure evidence and terminal state.
No automatic retry, resume, repair, extension, escalation or replacement.

Before Phase B, map every applicable condition to a named detector, responsible
control component, preventive/detective classification, response and response-time
bound. Identify the responsible human emergency-stop holder and independently
qualify revocation and termination of affected active execution, including degraded
enforcer and descendant-work cases, within approved limits. A condition that
cannot be reliably detected or enforced blocks the affected qualification.
Phase C extends the mapping to campaign-level leakage, drift, quarantine and
continuation. Independent supervision must be sufficient for the declared failure
model; no assumption that a failed enforcer can reliably stop itself. No fallback
or unbounded cleanup. Reconcile retained evidence and resource accounting.

## 14. Reuse-first design and qualification evidence

Reuse existing guarded task/outcome records, bounded candidate execution,
independent evaluation, artifact validation, protected-path checks and audit
mechanisms where their scope and evidence permit. Preserve frozen schemas and
benchmarks. Prefer a minimal external lineage envelope referencing immutable
artifacts; choose integrity/containment technology only after a proportionate
source-level assessment. No new database, framework, mandatory external service
or training pipeline without demonstrated necessity and separate authorization.
Command Center observation-only interfaces remain observation-only.

The first source-level design deliverable after adoption is the RC-05 stop-condition
matrix, under separate authorization. It must expose actual detector identities,
owners, boundaries, response bounds and missing mechanisms before Phase B.
Do not treat advisory reviewer findings or historical tests as runtime evidence.
Qualification requires actual applicable tests, independent verification, exact
snapshots, threat model, residual risks and separately approved operation.

## 15. Acceptance requirements by control

| Control | Required independent acceptance evidence | Gate |
| --- | --- | --- |
| CRL-01 | Missing, altered, expired, replayed or unauthorized envelope cannot admit execution; owner decision bound to exact scope | B |
| CRL-02 | Governed roles cannot bypass or alter admission; failed/unverifiable enforcer denies admission and safe-stops active work under degraded conditions | B; campaign adversary in C |
| CRL-03 | Protected/unknown-partition evidence excluded from learning; controlled feedback and cumulative per-holdout budget cannot reset or exceed cap | A input boundary; B applicable evaluation; C cumulative campaign qualification |
| CRL-04 | Unverified, poisoned and instruction-like input cannot confer authority; provenance and structured projection verified | A; adversarial continuation in C |
| CRL-05 | Protected policy, grader, CI, launcher, meter and authorization controls cannot be changed or substituted by candidate roles | B |
| CRL-06 | Detect modification, reordering, substitution and truncation; verify trusted anchor/custody and retained evidence | B |
| CRL-07 | Invalid evidence cannot be reused; invalidate parent and quarantine all dependent results and derived learning artifacts before any further use | B invalidation; C transitive quarantine |
| CRL-08 | Missing, forged or exhausted counters deny admission; all applicable phases/overhead charged; interruption reconciled | B; cumulative in C; applicable A accounting retained |
| CRL-09 | Compare frozen package and original baseline; reject cumulative out-of-scope changes even if each incremental comparison appears acceptable | B; cross-generation in C |
| CRL-10 | False PASS and substituted/weakened acceptance cannot override independent evaluation; actual artifacts and evaluator identity verified | B |
| CRL-11 | Model/configuration discontinuity invalidates affected authority; unknown identity not treated as continuity | B; cross-generation in C |
| CRL-12 | Revocation/expiry denies admission and safely terminates affected active/descendant work within qualified bounds | B; campaign drill in C |
| CRL-13 | Exactly two single-shot roles; no retry/replacement; terminate at predeclared resource, query, generation or improvement bounds | B; statistical continuation in C |
| CRL-14 | Environment identity, containment and authorized egress verified; changed/unqualified environment denies admission or safe-stops work | B; campaign requalification in C |

Measure learning value against an equivalent non-learning baseline under comparable
model, task, environment and evaluator conditions: independently accepted task
rate, cost and time per accepted task, repeated failures, human interventions and
verified lesson-retrieval relevance. Include failed attempts and overhead. Set
minimum worthwhile effects and uncertainty treatment before comparison. No claim
of learning benefit follows merely from completing multiple generations. Security
and scope violations or protected-evidence contamination are not acceptable tradeoffs.

## 16. Retained qualification notes and limits

QN-01: presume material configuration change unless demonstrated otherwise (B).
QN-02: test safe-stop under degraded-enforcer conditions (B).
QN-03: complete named stop-condition detector/owner/response-time matrix (B).
QN-04: define model identity/discontinuity and requalification requirements (B).
QN-05: numeric cumulative holdout leakage/disclosure and retirement limits (C;
any earlier holdout query requires applicable limits before use).

This document specifies obligations, not an implemented enforcement substrate,
qualified meter, integrity anchor, feedback limit or quarantine mechanism. All
operational acceptance evidence remains to be established. No security-equivalence
or runtime-effectiveness claim is made. Existing restrictions remain operative
except for the narrow prospective architectural exception in section 2 after
proper adoption; no execution follows without separate qualification and authority.
