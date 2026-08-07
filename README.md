# prescriptions-service

prescriptions-service — domain: pharmacy

- **Port:** 8501
- **Language:** Python 3.11 + Flask
- **Database:** `pharmacy` (Postgres, table `prescriptions`)
- **Event bus:** Kafka

## API

| Method    | Path                       |
|-----------|----------------------------|
| GET       | `/api/prescriptions/`          |
| POST      | `/api/prescriptions/`          |
| GET       | `/api/prescriptions/<id>`      |
| PUT/PATCH | `/api/prescriptions/<id>`      |
| DELETE    | `/api/prescriptions/<id>`      |
| GET       | `/health`                  |
| GET       | `/ready`                   |

## Events

**Publishes:** prescription.issued
**Subscribes:** (none)

## HTTP peer dependencies

- `patients-service`
- `providers-service`
- `drug-interactions-service`
- `formulary-service`
- `notifications-service`
- `audit-log-service`

## Local dev

```bash
pip install -e ../../libs/py-healthcare-common
pip install -r requirements.txt
cp .env.example .env
(cd ../../infra && docker compose up -d postgres kafka kafka-init)
python -m app.main
```

## Tests

```bash
pytest
```
