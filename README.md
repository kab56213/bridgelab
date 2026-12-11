# BridgeLab

**Build Skills. Solve Problems. Create Impact.**

BridgeLab is an independent, Python-based learning platform for practical data, technology, business, and operations challenges. Participants work from structured project briefs and synthetic datasets, submit their work, and receive evaluations against published criteria.

**Created by [Kwame Amponsem Bremang](https://github.com/kab56213)** · [LinkedIn](https://www.linkedin.com/in/kwamebremang)

> **Portfolio repository:** This public source snapshot excludes the live participant database, uploaded submissions, deployment credentials, and private production configuration. Some workflows need initialization to run locally.

## Project portfolio

BridgeLab brings together challenge design, synthetic datasets, participant workflows, scoring and submission security. Explore my other deployed project, [TransferPath](https://github.com/kab56213/TransferPath), for an example of education-focused data analytics and REST API development.

## Why I Built It

I wanted to create an environment where people learn by solving realistic problems, not just watching tutorials. BridgeLab brings project briefs, data resources, participant workflows, and structured evaluation together.

## Features

- **Challenge catalog:** Data, technology, business, and operations challenges with briefs and sample datasets.
- **Participant workflows:** Registration, login, enrollment, submissions, and progress tracking.
- **Submission controls:** File validation, size limits, archive checks, and participant-level access control.
- **Administrative tools:** Challenge administration, submission review, scoring, and winner-management components.
- **Evaluation:** Rubrics emphasizing accuracy, problem-solving, feasibility, communication, and originality.
- **Testing:** Automated test modules for account isolation, upload security, and file handling.

These features are represented in the codebase; not every workflow has been independently verified in a fresh deployment.

## Technology

| Area | Technology |
| --- | --- |
| Web application | Python, Flask, Jinja |
| Data and storage | SQLite, Pandas, NumPy |
| Reporting | Matplotlib, CSV |
| Security controls | CSRF protection, access control, file validation |
| Testing | Python unittest |
| Local server | Waitress |

## Repository Structure

```text
bridgelab/
├── auth/
├── challenges/
├── evaluation/
├── operations/
├── platform/
├── reports/
├── src/
├── tests/
├── requirements.txt
└── serve.py
```

## Example Challenges

Synthetic learning scenarios include retail performance, cybersecurity events, healthcare efficiency, student outcomes, and transportation reliability. These do not contain real client data.

## Local Development

1. Install Python 3.11+ and create a virtual environment.
2. Install dependencies:

```bash
python -m pip install -r requirements.txt
```

3. Configure local development settings without committing passwords or secrets.
4. Review `platform/config.py`, database initialization, and deployment configuration before running the application.
5. Run applicable tests in a safe local test environment:

```bash
python -m unittest discover -s tests -p 'test_*.py'
```

Some integration tests require extra setup or an initialized test database.

## Engineering Considerations

- **Access isolation:** Prevent one participant from accessing another participant's submissions.
- **Upload safety:** Validate file types, signatures, sizes, and archive contents. These checks are not antivirus scanning.
- **Privacy:** Keep real participant records and production data outside source control.
- **Testing:** Use synthetic data and isolated databases for development.

## Current Status

BridgeLab has evolved beyond its pilot design and includes application modules and tests. The public repository demonstrates its implementation, but it is not a one-click production deployment.

## Future Improvements

- Document reproducible local database initialization.
- Add screenshots and a walkthrough.
- Expand automated CI testing and document its coverage.
- Improve dependency and security checks.

## Attribution

BridgeLab is an independent educational project. Fictional challenge scenarios do not imply affiliation with any employers, schools, or organizations.
