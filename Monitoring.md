The backend is monitored by prometheus; a metric dashboard is exposed on grafana using prometheus as datasource.
Also an alert manager is defined by prometheus that alerts on slack if the backend goes down.

To run the monitoring suite:
```/docker_scripts/monitoring```

## Locust
```bash
locust -f tests/load_tests/locustfile.py --host http://localhost:8000
```