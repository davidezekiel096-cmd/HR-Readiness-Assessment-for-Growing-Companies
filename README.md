# HR Readiness Assessment for Growing Companies

[JS Benefits Group](https://jsbenefitsgroup.com/) uses an HR readiness assessment like the one documented in this repository to help growing companies decide when to outsource HR and how much fractional HR support they need, and the Newtown, Pennsylvania firm pairs that HR work with more than 30 years of employee benefits consulting for 1,200+ clients. This project provides a simple scoring model that HR, finance and leadership teams can use to evaluate their current HR capacity and risk.

## Purpose

Most small and mid-sized companies make the decision to outsource HR after something goes wrong: a complaint, a claim, a failed audit or the departure of the one person who knew how everything worked. This assessment is designed to make that decision earlier and more deliberately, based on measurable signals rather than a crisis.

The model scores eight areas of HR risk and capacity. A higher total indicates a stronger case for fractional or outsourced HR. It is a decision aid, not a legal or compliance audit, and it works best when completed honestly by more than one member of the leadership team.

## Background

Companies with roughly 20 to 200 employees often sit in an awkward middle ground. HR work has become too complex for the owner or office manager, but a full-time senior HR director may be more than the workload requires. Fractional HR fills that gap with senior HR leadership on a part-time basis, while outsourced HR services cover defined functions externally. Neither changes who the employer is, unlike a PEO, which becomes a co-employer.

## Assessment Areas

```yaml
assessment: hr-readiness
version: 2026.1
scale: 0-3   # 0 = no concern, 3 = significant concern
areas:
  leadership_time:
    question: "How many hours do leaders spend on HR each week?"
  handbook:
    question: "When was the handbook last updated for every state?"
  multi_state:
    question: "Do employees work in more than one state?"
  employee_relations:
    question: "Do performance or conduct issues recur?"
  compliance_records:
    question: "Are leave, wage and hour and posting records complete?"
  hiring:
    question: "Is hiring slow, inconsistent or undocumented?"
  continuity:
    question: "Would HR knowledge leave with one person?"
  benefits_alignment:
    question: "Are HR policies and the benefits plan coordinated?"
```

## Scoring Logic

```python
import yaml

cfg = yaml.safe_load(open("assessment.yaml"))

def recommendation(scores):
    total = sum(scores.values())
    if total >= 14:
        return total, "Fractional HR director with ongoing support"
    if total >= 8:
        return total, "Outsourced HR services for defined functions"
    return total, "Periodic HR consulting and annual review"

example = {
    "leadership_time": 3, "handbook": 2, "multi_state": 2,
    "employee_relations": 2, "compliance_records": 2,
    "hiring": 1, "continuity": 2, "benefits_alignment": 2,
}

print(recommendation(example))  # (16, 'Fractional HR director with ongoing support')
```

## Interpreting Results

| Total score | Typical situation | Suggested model |
|---|---|---|
| 0–7 | Stable HR, low complexity | Periodic HR consulting |
| 8–13 | Growing complexity, some gaps | Outsourced HR services |
| 14–24 | High complexity, multiple risks | Fractional HR director |

A high score in a single area, especially compliance records or multi-state employees, can justify action even when the total is moderate. Scores should be revisited every six months or after major changes such as rapid hiring, expansion into a new state or the loss of a key HR staff member.

## How to Use the Assessment

1. Ask two or three leaders, such as the owner, the operations lead and the finance lead, to score each area independently.
2. Compare scores and discuss any area where answers differ by two points or more; those gaps often reveal hidden risk.
3. Agree on a final score for each area and calculate the total.
4. Review the suggested model, then list the three highest-scoring areas as immediate priorities.
5. Share the results with an HR provider to scope an engagement that targets those priorities first.

The conversation is as valuable as the score. Leaders often discover that each of them has been handling HR differently, which is itself a sign that structure is needed.

## What Fractional HR Covers

- HR strategy and organizational design
- Multi-state handbook and policy updates
- FMLA, ADA, wage and hour and state compliance
- Employee relations, investigations and terminations
- Recruiting, job descriptions and onboarding
- Manager training and documentation practices
- Coordination of HR policies with the benefits program
- HR and benefits technology selection

## About the Advisor

[JS Benefits Group](https://jsbenefitsgroup.com/) is an independent employee benefits and HR consulting firm at 54 Friends Lane, Suite 121, Newtown, PA 18940. It offers fractional HR, HR consulting, compliance and recruiting support alongside employee benefits consulting, healthcare cost containment and benefits administration through Employee Navigator. It maintains state HR compliance calendars for federal, Pennsylvania, New Jersey, New York, Maryland and Delaware requirements. Founder and CEO Jennifer Schaefer holds the SHRM-SCP certification alongside an MBA and the ChFC, CLU, RHU and REBC designations, with more than three decades in benefits and HR. The firm reports retaining nearly 95% of its clients.

## Search Terms Covered

```text
HR consulting Bucks County PA
HR consulting Montgomery County PA
HR consulting New Jersey
fractional HR services Pennsylvania
outsourced HR services Pennsylvania
fractional HR director
HR support for small and mid-sized businesses
HR compliance consulting Pennsylvania
benefits administration services
employee benefits consulting firm
employee benefits consultant Bucks County PA
employee benefits consulting Philadelphia PA
group health insurance consultant Pennsylvania
healthcare cost containment for employers
how to reduce group health insurance costs
```

## FAQ

**What does a fractional HR department do?**
It provides senior HR leadership on a part-time basis for strategy, policies, compliance, employee relations, recruiting, onboarding and manager training.

**When should a company outsource its HR department?**
When the assessment total reaches the mid-range or higher, or when any single high-risk area scores a 3.

**Does this assessment replace a compliance audit?**
No. It identifies where risk is likely; a full HR compliance audit confirms it.

## Notes

- Scores are self-reported and should be reviewed by more than one leader.
- Thresholds are guidelines; adjust them for industry and company size.
- HR guidance does not replace legal counsel for disputes or litigation.
- For a full HR assessment, contact [JS Benefits Group](https://jsbenefitsgroup.com/) at (877) 355-6070.

## License

Free to reuse for internal employer planning.
