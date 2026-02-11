# mlops_lab_02 — Airflow Iris KNN Pipeline

This project demonstrates a simple MLOps-style workflow orchestrated with **Apache Airflow**. It runs an **Iris dataset** pipeline that:

- loads data (`load_data_task`)
- preprocesses it (`data_preprocessing_task`)
- trains a **KNN** model and saves it (`build_save_model_task`)
- loads the saved model (`load_model_task`) to validate

## Repository structure (high level)

- `docker-compose.yaml` — Airflow + Postgres + Redis + Celery services
- `.env` — sets `AIRFLOW_IMAGE_NAME` and `AIRFLOW_UID`
- `dags/`
  - `airflow_pipeline.py` — the Airflow DAG definition (pipeline orchestration)
  - `src/iris_knn_functions.py` — Python functions used by tasks
  - `data/` — data used/produced by the pipeline
  - `model/` — saved model artifacts
- `logs/` — Airflow task logs
- `config/airflow.cfg` — Airflow configuration

## Prerequisites

- Docker Desktop
- Enough Docker resources
- Port **8080** available on your machine (Airflow API server/UI)

## How to run

1. From the repo root (the folder containing `docker-compose.yaml`), start Airflow initialization:

```
docker compose up airflow-init
```

2. After initialization, you can start the Airflow web server:

```
docker-compose up -d
```

3. Access the Airflow UI at `http://localhost:8080`.
4. Login using Username and Password as `airflow`.
5. Trigger the DAG under the DAGs tab.
6. Observe the outputs.
7. Logout and stop docker using
```
docker-compose down
```

## Code structure

- `dags/airflow_pipeline.py` — the Airflow DAG definition (pipeline orchestration)
- `src/iris_knn_functions.py` — Python functions used by tasks
- `data/` — data used/produced by the pipeline
- `model/` — saved model artifacts
