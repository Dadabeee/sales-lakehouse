# Soda: observing data quality

Checks for Soda and templates that route alerts, both aimed at monitoring the quality of the warehouse, are defined in
this directory.

## Contents

- Configuration of the Soda datasource:
  - [configuration.yml](configuration.yml)
- Quality checks on Gold:
  - [gold_quality.yml](checks/gold_quality.yml)
- Template to route alerts:
  - [alert-routing.example.yml](alerts/alert-routing.example.yml)

## Running a scan

```bash
pip install -r requirements-quality.txt
python scripts/run_soda_scan.py --checks quality/soda/checks/gold_quality.yml
```

To scan against one target:

```bash
python scripts/run_soda_scan.py --checks quality/soda/checks/gold_quality.yml --target stage
```

## Routing of alerts

- Failures can go to a receiver over a webhook (Slack, Teams, or a router for incidents) if `SODA_ALERT_WEBHOOK_URL` is set.
- Routing through SNS is optional, and is turned on with `SODA_ALERT_SNS_TOPIC_ARN`.
- The script that is the entry point:
  - [run_soda_scan.py](../../scripts/run_soda_scan.py)
