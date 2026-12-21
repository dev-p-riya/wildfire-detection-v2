# Contributing

Thanks for your interest in improving Wildfire Detection.

## Getting started

1. Fork and clone the repository.
2. Create a virtual environment and install dependencies
   (see the Setup section in [README.md](README.md)).
3. Copy `.env.example` to `.env` and fill in your own values.
   Never commit `.env`, API keys, databases, or model artifacts.

## Making changes

- Keep changes focused: one fix or feature per pull request.
- Match the existing code style (plain Django, small modules in
  `detection/`, management commands for data pipelines).
- Add or update tests in `detection/tests.py` for behaviour you change.
- Run the test suite before opening a pull request:

  ```bash
  python manage.py check
  python manage.py test
  ```

- If you add a management command or environment variable, document it
  in the README.

## Reporting issues

Please include what you ran, what you expected, what happened instead,
and your Python/Django versions. Do not paste secret keys or `.env`
contents into issues.

## Data and safety note

Detections are satellite heat anomalies, not confirmed fires, and risk
scores are experimental. Contributions should not present the output as
suitable for emergency decisions.
