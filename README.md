# Data Engineering Exercises

Four small, self-contained exercises. Each one has its own Dockerfile and `compose.yaml`.

| Folder | What it does |
|---|---|
| `exec_1` | A minimal HTTP server using only the standard library (`http.server`), on port 8000 |
| `exec_2` | Starts a NOAA weather CSV download and pandas analysis (the analysis code is commented out) |
| `exec_3` | Streams a large gzipped JSON file over HTTP and writes it to disk line by line, without loading it into memory |
| `exec_4` | Flattens nested JSON files into CSV, trying several text encodings |

## Run an exercise

```bash
cd exec_3
docker compose up --build
```

Note: `exec_2` and `exec_4` mount a host path (`/home/sardor/bg_data/...`) in their `compose.yaml`. Change it to a path on your machine.
