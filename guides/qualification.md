# Claude Qualification Guide: Inbound Scoring & Fit Evaluation

[Back to LinkedIn Funnel](../README.md) · [Previous: Collection](profile-watcher.md) · [Next: Conversations](dm-conversion.md)

The qualification engine turns raw LinkedIn engager data into an objective, score-backed shortlist of qualified B2B buyers. It evaluates **Company Fit** and **Persona Fit** independently so high personal engagement never masks an unqualified organization.

---

## 1. Defining Your Rubrics

Describe your target buyer in `company/` (see `icp.example.md` and `persona.example.md`) and use `templates/icp-rubric.md` as the worksheet. Agents read these; the CLI does not. The CLI applies the fixed rules in `linkedin_funnel/qualification.py`.

### Scoring Structure (100 Points Each)

| Metric | Target Sweet Spot | Pass Threshold | Disqualifiers |
|---|---|---|---|
| **Company Fit** (100 pts) | 20–250 employees, B2B SaaS, funded/scaling | ≥ 70 / 100 | B2C retail, non-profits, agency interns |
| **Persona Fit** (100 pts) | Founder, CEO, VP Sales, Head of Growth | ≥ 70 / 100 | Individual contributors, students, job-seekers |

---

## 2. Running Qualification with Claude & CLI

Run evaluation locally on any candidate JSON file using the built-in CLI:

```bash
# Qualify a candidate profile record
python3 -m linkedin_funnel qualify examples/prospect.example.json

# Or ask Claude Code directly
claude "Evaluate the prospect in examples/prospect.example.json against company/icp.example.md"
```

### JSON Output Contract

The qualification engine produces structured JSON matching [`templates/qualification-output.schema.json`](../templates/qualification-output.schema.json):

```json
{
  "company_score": 100.0,
  "persona_score": 90.0,
  "company_disqualified": false,
  "persona_disqualified": false,
  "fit_status": "qualified",
  "company_reason": "Strong B2B ICP match with ideal headcount and industry alignment.",
  "persona_reason": "High-leverage economic buyer or direct functional decision-maker.",
  "missing": [],
  "evidence_used": [
    "Business model: b2b saas",
    "Target headcount tier: 45 employees",
    "Target vertical: enterprise software",
    "Executive leadership with primary revenue and GTM budget ownership"
  ]
}
```

---

## 3. Calibration Workflow

1. **Verify Baseline Test Suite**:
   ```bash
   python3 -m unittest tests/test_qualification.py -v
   ```
2. **Review Calibration Cases**:
   - `test_ideal_b2b_founder_qualified`: Must pass with `fit_status: qualified`.
   - `test_b2c_intern_disqualified`: Must fail immediately on company and persona gates.
   - `test_borderline_review_case`: Flags ambiguous headcount for manual review.
3. **Audit Before Outreach**:
   Only candidates with `fit_status: qualified` and zero disqualification flags advance to consultative direct messaging in [`guides/dm-conversion.md`](dm-conversion.md).
