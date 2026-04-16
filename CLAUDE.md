# Grants Platform

## Project Overview

A web-based grant management platform for MHCLG. Supports multiple grant programmes. Two user types:

- **Applicants**: Organisations applying for grant funding
- **Assessors**: Department staff reviewing, scoring, and making funding decisions

Application form sections, assessment criteria, and eligibility rules are data-driven per programme — designed so a no-code form builder can be added later without structural changes.

---

## Tech Stack

| Layer | Choice | Rationale |
|---|---|---|
| Framework | Flask (Python) | Lightweight, fast to build, Jinja2 templates |
| Database | PostgreSQL + SQLAlchemy | Robust ORM, Flask-SQLAlchemy integration |
| Migrations | Flask-Migrate (Alembic) | Schema version control |
| Auth | Flask-Login + Flask-Bcrypt | Session-based auth, password hashing |
| Forms | WTForms + Flask-WTF | Validation, CSRF protection |
| Styling | GOV.UK Frontend | GOV.UK Design System compliant |
| Jinja macros | govuk-frontend-jinja | GOV.UK components as Jinja2 macros |
| Form widgets | govuk-frontend-wtf | WTForms fields rendered as GOV.UK components |
| File uploads | Local filesystem or S3 (boto3) | Budget Excel, PDFs, letters |
| Deployment | Render or Railway | Simple Postgres + Flask deployment |

---

## Architecture

```
/app
  __init__.py          — app factory, register blueprints
  models.py            — SQLAlchemy models
  /blueprints
    public.py          — landing page, eligibility checker
    applicant.py       — applicant portal routes
    assessor.py        — assessor portal routes (role-gated)
    auth.py            — login, register, logout
  /templates
    /public/
    /applicant/
      apply_step1.html ... apply_step7.html
      dashboard.html
    /assessor/
      applications.html
      application_detail.html
      dashboard.html
    /auth/
    base.html
  /static
  scoring.py           — weighted score calculation logic
  forms.py             — WTForms definitions
config.py              — config classes (Dev/Prod)
run.py                 — entry point
requirements.txt
```

---

## Data Model (key tables)

### `programmes`
- id, name, slug, description
- total_budget, currency
- eligibility_rules (JSONB — evaluated at runtime, not hardcoded in forms)
- active (bool)

### `form_fields`
- id, programme_id (FK)
- key (e.g. `proposal_part1`)
- label, hint
- field_type (text | textarea | radio | checkboxes | file)
- options (JSONB — for radio/checkboxes choices)
- order, required (bool)
- step (integer — which page of the multi-step form this appears on)

### `assessment_criteria`
- id, programme_id (FK)
- key (e.g. `proposal2`)
- label, hint
- weight (integer — percentage, must sum to 100 per programme)
- order

### `organisations`
- id, name, charity_number, org_type
- annual_income, years_experience
- contact_name, contact_email, address

### `applications`
- id, programme_id (FK), org_id (FK)
- status (draft | submitted | under_review | approved | rejected)
- responses (JSONB — keyed by `form_field.key`)
- amount_requested
- submitted_at

### `documents`
- id, application_id (FK)
- field_key (matches a `form_field.key` of type `file`)
- storage_path, filename, uploaded_at

### `assessments`
- id, application_id (FK), assessor_id (FK)
- weighted_total (calculated)
- recommendation (fund | reject | refer)
- completed_at

### `assessment_scores`
- id, assessment_id (FK), criterion_id (FK to `assessment_criteria`)
- score (0–3)
- notes (mandatory)

### `users`
- id, email, role (applicant | assessor | admin)
- org_id (null for assessors)

---

## Scoring Logic

Criteria and weights are loaded from the `assessment_criteria` table at runtime — not hardcoded. Maximum possible score is always 300 (scores 0–3 × weights that sum to 100).

**Auto-reject rule**: any criterion scoring 0 → application rejected regardless of total.

```python
# scoring.py
def calculate_weighted_score(scores_by_criterion_id: dict, criteria: list) -> int:
    """
    scores_by_criterion_id: {criterion.id: score (0-3)}
    criteria: list of AssessmentCriteria ORM objects with .id and .weight
    """
    return sum(
        scores_by_criterion_id.get(c.id, 0) * c.weight
        for c in criteria
    )

def has_auto_reject(scores_by_criterion_id: dict, criteria: list) -> bool:
    return any(
        scores_by_criterion_id.get(c.id, 0) == 0
        for c in criteria
    )
```

---

## Key User Flows

### Applicant Flow
1. **Eligibility checker** — questions and rules loaded from `programme.eligibility_rules` JSONB
2. **Register** — email/password via Flask-Login + Flask-Bcrypt, create org profile
3. **Multi-step application form** — steps and fields loaded from `form_fields` table, rendered via GOV.UK Jinja macros (not WTForms), responses saved to `applications.responses` JSONB
4. **Document upload** — triggered by any `form_field` of `field_type = file`
5. **Review & submit** — read-only summary, confirm and submit (cannot withdraw after)
6. **Status tracking** — dashboard showing: submitted → under review → outcome

### Assessor Flow
1. **Application list** — filter by programme, status, score
2. **Application detail** — side-by-side: applicant responses + scoring form
3. **Score each criterion** — criteria loaded from `assessment_criteria` table; score 0–3 with mandatory notes per criterion
4. **Flag for moderation** — if borderline or conflicted
5. **Funding allocation dashboard** — ranked list, running total against `programme.total_budget`

---

## Eligibility Rules

Rules are stored as JSONB on `programmes.eligibility_rules` and evaluated at runtime — not hardcoded in WTForms validators. This keeps them changeable per programme and extensible to a future admin UI.

Example structure (EHCF):
```json
{
  "rules": [
    {"field": "org_type", "operator": "in", "value": ["charity", "CIO", "CIC", "community_benefit_society", "parochial_church_council"]},
    {"field": "annual_income", "operator": "lte", "value": 5000000},
    {"field": "years_experience", "operator": "gte", "value": 3},
    {"field": "operates_in_england", "operator": "eq", "value": true}
  ]
}
```

A small `check_eligibility(org, rules)` function evaluates these at the eligibility checker step and before submission.

---

## Key Dependencies (requirements.txt)

```
flask
flask-sqlalchemy
flask-migrate
flask-login
flask-bcrypt
flask-wtf
wtforms
psycopg2-binary
python-dotenv
govuk-frontend-jinja
govuk-frontend-wtf
boto3          # only if using S3 for file storage
```

## GOV.UK Frontend Setup

### Flask app factory (`app/__init__.py`)
```python
from jinja2 import ChoiceLoader, PackageLoader, PrefixLoader
from govuk_frontend_wtf.main import WTFormsHelpers

def create_app():
    app = Flask(__name__)

    app.jinja_loader = ChoiceLoader([
        PackageLoader("app"),
        PrefixLoader({
            "govuk_frontend_jinja": PackageLoader("govuk_frontend_jinja"),
            "govuk_frontend_wtf": PackageLoader("govuk_frontend_wtf"),
        }),
    ])

    WTFormsHelpers(app)
    # ... register blueprints, db, login_manager etc.
```

### Base template (`templates/base.html`)
```html
<!DOCTYPE html>
<html lang="en" class="govuk-template">
<head>
  <link rel="stylesheet" href="{{ url_for('static', filename='govuk-frontend.min.css') }}">
</head>
<body class="govuk-template__body">
  {% from 'govuk_frontend_jinja/components/skip-link/macro.html' import govukSkipLink %}
  {{ govukSkipLink({'text': 'Skip to main content', 'href': '#main-content'}) }}
  {% include 'partials/header.html' %}
  <div class="govuk-width-container">
    <main class="govuk-main-wrapper" id="main-content">
      {% block content %}{% endblock %}
    </main>
  </div>
  <script src="{{ url_for('static', filename='govuk-frontend.min.js') }}"></script>
</body>
</html>
```

### Form field example (`forms.py` + template)
```python
# forms.py
from govuk_frontend_wtf.wtforms_widgets import GovTextInput, GovSubmitInput, GovRadioInput
from wtforms import StringField, RadioField
from wtforms.validators import DataRequired

class OrganisationForm(FlaskForm):
    name = StringField("Organisation name", widget=GovTextInput(), validators=[DataRequired()])
    org_type = RadioField("Organisation type", widget=GovRadioInput(), choices=[
        ("charity", "Registered charity"),
        ("CIO", "Charitable Incorporated Organisation (CIO)"),
        ("CIC", "Community Interest Company (CIC)"),
    ])
    submit = SubmitField("Continue", widget=GovSubmitInput())
```

```html
<!-- template -->
{% from 'govuk_frontend_jinja/components/error-summary/macro.html' import govukErrorSummary %}
{% if form.errors %}
  {{ govukErrorSummary({'titleText': 'There is a problem', 'errorList': wtforms_errors(form)}) }}
{% endif %}
<form method="POST">
  {{ form.hidden_tag() }}
  {{ form.name(params={'label': {'text': 'Organisation name'}}) }}
  {{ form.org_type() }}
  {{ form.submit() }}
</form>
```

### GOV.UK Frontend assets
Download `govuk-frontend.min.css` and `govuk-frontend.min.js` from the [GOV.UK Frontend releases](https://github.com/alphagov/govuk-frontend/releases) and place in `app/static/`.

---

## WTForms Usage Boundaries

WTForms is used **only** for forms with static, known-at-build-time fields:
- Login / registration
- Assessor scoring (always the same shape: score + notes per criterion)

**Do not use WTForms for application form sections.** Those fields are dynamic (defined in `form_fields` table) and must be rendered directly via GOV.UK Jinja macros. This keeps the door open for a no-code form builder without requiring structural changes.

---

## Seed Data (for hackathon)

Populate `programmes`, `form_fields`, and `assessment_criteria` via a `seed.py` script using EHCF as the first programme. This proves out the data-driven approach without needing an admin UI on day one. See `refs/ehcf-prospectus.md` for the source data.

---

## Environment Variables

```
FLASK_SECRET_KEY=
DATABASE_URL=postgresql://user:pass@localhost/grants_platform
UPLOAD_FOLDER=uploads/       # or S3 bucket name
```