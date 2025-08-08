# Docker and Kubernetes Monitoring Tools

Scripts for monitoring Docker containers and Kubernetes pods in real-time, outputting CSV data for analysis.

## Scripts

### `log-docker-top-pod`
Monitors Docker container statistics in CSV format.

**Usage:** `./log-docker-top-pod [container_names...]`

**Output:**
```
timestamp,id,name,cpu_pct,mem_pct,mem_usage,mem_total
2024-01-15T10:30:45+00:00,abc123,my-container,2.5%,15.2%,256Mi,1Gi
```

**Features:**
- Continuous monitoring with timestamps
- CSV output for easy parsing
- Filter by container names
- Shows CPU%, memory%, usage, and total memory

### `log-k8s-top-pod`
Monitors Kubernetes pod resource usage in CSV format.

**Usage:** `./log-k8s-top-pod [pod_names...]`

**Output:**
```
timestamp,pod,cpu,memory
2024-01-15T10:30:45+00:00,my-app-pod,50m,128Mi
```

**Features:**
- Continuous monitoring with timestamps
- CSV output for easy parsing
- Filter by pod names
- Shows CPU (millicores) and memory usage
- 3-second polling interval

## Usage Examples

**Monitor all containers/pods:**
```bash
./log-docker-top-pod > docker-stats.csv
./log-k8s-top-pod > k8s-stats.csv
```

**Monitor specific containers/pods:**
```bash
./log-docker-top-pod my-app | tee docker-app-stats.csv
./log-k8s-top-pod my-app-pod | tee k8s-app-stats.csv
```
