# Quality Gates

Each stage has acceptance criteria. Don't advance without meeting them.

## Gate 1: Idea → Expansion

**Requirement:** Idea is captured and persisted.

**Checklist:**
- [ ] File exists in `ideas/`
- [ ] Has timestamp and title
- [ ] Raw content is present

**Fail if:** Idea isn't written down.

## Gate 2: Expansion → Consultation

**Requirement:** Human confirms the idea is understood correctly.

**Checklist:**
- [ ] Core problem statement is clear
- [ ] Success criteria are defined
- [ ] Constraints are documented
- [ ] Human has confirmed understanding

**Fail if:** You can't explain the idea in one sentence.

## Gate 3: Consultation → OpenSpec

**Requirement:** Minimum expert perspectives documented.

**Checklist:**
- [ ] At least 3 expert domains reviewed
- [ ] Each review has STRENGTHS, CONCERNS, RECOMMENDATIONS
- [ ] Major concerns have documented responses

**Fail if:** Only 1-2 perspectives, or concerns are unaddressed.

## Gate 4: OpenSpec → Approval

**Requirement:** Complete specification package.

**Checklist:**
- [ ] Proposal document exists (vision, scope, constraints)
- [ ] Task breakdown exists (atomic, with acceptance criteria)
- [ ] Business value articulated
- [ ] Consultation recommendations addressed

**Fail if:** Missing documents or unactionable tasks.

## Gate 5: Approval → Development

**Requirement:** Explicit human approval.

**Checklist:**
- [ ] Human has reviewed all spec documents
- [ ] Approval decision is recorded with timestamp
- [ ] If rejected, feedback captured for iteration

**Fail if:** No approval record, or approval is implicit/assumed.

## Gate 6: Development → Retrospective

**Requirement:** All tasks complete.

**Checklist:**
- [ ] All spec tasks marked done
- [ ] Tests pass (if applicable)
- [ ] Follows the approved spec

**Fail if:** Incomplete tasks or major spec deviations.

## Blocking vs Advisory

| Gate | Type | Consequence of Skip |
|------|------|---------------------|
| 1 | Advisory | Idea gets lost |
| 2 | Advisory | Build wrong thing |
| 3 | Advisory | Miss obvious problems |
| 4 | Advisory | Unclear requirements |
| 5 | **Blocking** | Unauthorized work |
| 6 | Advisory | No learning captured |

**Gate 5 is the hard gate.** The others help you, but approval is mandatory.

## Enforcement Philosophy

Gates aren't bureaucracy. They're checkpoints that save time.

**Every gate you skip** = problems you'll discover later when they're expensive to fix.

**The 5-minute question:** Can you spend 5 minutes at this gate to save 5 hours of rework?

## When to Skip Gates

**Never skip Gate 5.** The others have legitimate shortcuts:

- **Trivial changes:** Typo fixes don't need consultation
- **Emergency fixes:** Document retroactively
- **Learning projects:** Lighter process is fine

For real projects, run the full pipeline.
