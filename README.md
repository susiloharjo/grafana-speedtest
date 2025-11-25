# Grafana Speedtest Monitoring

A Docker-based monitoring solution that continuously tracks your internet connection speed using Speedtest.net and visualizes the data in Grafana dashboards.

## Overview

This project provides a complete monitoring stack for internet speed tests, consisting of:

- **Speedtest Exporter**: Runs periodic speed tests and exposes metrics in Prometheus format
- **Prometheus**: Collects and stores time-series metrics from the speedtest exporter
- **Grafana**: Provides beautiful dashboards to visualize download/upload speeds, ping, and jitter

## Architecture

```
┌─────────────────┐     ┌─────────────┐     ┌──────────┐
│ Speedtest       │────▶│ Prometheus  │────▶│ Grafana  │
│ Exporter        │     │             │     │          │
│ (Port 9798)     │     │ (Port 9090) │     │(Port 3000)│
└─────────────────┘     └─────────────┘     └──────────┘
```

## Prerequisites

- Docker and Docker Compose installed
- Internet connection for speed tests

## Quick Start

### 1. Clone or Download

```bash
git clone <repository-url>
cd grafana-speedtest
```

### 2. Start the Services

```bash
docker-compose up -d
```

This will start three containers:
- `speedtest-exporter`: Runs speed tests every 5 minutes
- `prometheus`: Scrapes metrics from the exporter
- `grafana`: Provides the visualization dashboard

### 3. Access the Services

- **Grafana Dashboard**: http://localhost:3000
  - Default credentials: `admin` / `admin` (you'll be prompted to change on first login)
- **Prometheus UI**: http://localhost:9090
- **Speedtest Exporter Metrics**: http://localhost:9798/metrics

## Configuration

### Prometheus Configuration (`prometheus.yml`)

The Prometheus configuration includes:

- **Scrape Interval**: 5 minutes (how often Prometheus collects metrics)
- **Scrape Timeout**: 120 seconds (important: speedtests can take 30-60+ seconds)
- **Target**: `speedtest:9798` (the exporter service)

**Important**: The 120-second timeout is crucial. Speedtests can take a long time to complete, and a shorter timeout will cause scraping failures.

### Speedtest Exporter

The speedtest exporter automatically:
- Accepts the Speedtest.net EULA on first run
- Runs speed tests periodically
- Exposes metrics on port 9798

Note: The exporter runs a full speed test each time Prometheus scrapes it, which is why the timeout needs to be long enough.

### Grafana Provisioning

Grafana is automatically configured with:
- **Datasource**: Prometheus (pre-configured)
- **Dashboard**: Speedtest-Exporter dashboard (if provided)

The provisioning files are in:
- `grafana-provisioning/datasources/` - Prometheus datasource configuration
- `grafana-provisioning/dashboards/` - Dashboard provisioning configuration

## Dashboard Features

The Speedtest-Exporter dashboard includes:

### Status Section
- **Status Panel**: Shows if the exporter is UP or DOWN
- **Server ID**: Displays the Speedtest.net server ID used for the last test

### Gauge Panels
- **Download Speed**: Current download speed in Mbps
- **Upload Speed**: Current upload speed in Mbps
- **Ping**: Latency in milliseconds
- **Jitter**: Network jitter in milliseconds

### Time Series Graphs
- **Download Speed Graph**: Historical download speeds over time
- **Upload Speed Graph**: Historical upload speeds over time
- **Ping and Jitter Graph**: Combined latency metrics over time

### Variables
- **Instance**: Filter by exporter instance (default: `speedtest:9798`)
- **Job**: Filter by job name (default: `speedtest`)

## Exporting/Importing Dashboards

### Export Dashboard

Via Grafana UI:
1. Open the dashboard
2. Click the gear icon (⚙️) → "JSON Model"
3. Copy the JSON or use "Save to file"

Via API:
```bash
curl -u admin:password http://localhost:3000/api/dashboards/uid/-fs18ztMz | \
  python3 -m json.tool > dashboard.json
```

### Import Dashboard

Via Grafana UI:
1. Go to Dashboards → Import
2. Upload the JSON file or paste the JSON

Via API:
```bash
curl -X POST -H "Content-Type: application/json" \
  -u admin:password \
  http://localhost:3000/api/dashboards/db \
  -d @speedtest-dashboard.json
```

See `export_dashboard.md` for detailed instructions.

## Troubleshooting

### No Data in Gauge Panels

**Symptom**: Gauges show "No data" but graphs show data.

**Solution**: Gauge panels require instant queries (`range: false`), not range queries. The dashboard JSON has been fixed with:
- All gauge panels set to `"range": false`
- Correct metric queries for each gauge
- Proper unit conversions

### Prometheus Target Shows "DOWN"

**Symptom**: In Prometheus (`http://localhost:9090/targets`), the speedtest target shows as DOWN with "context deadline exceeded" error.

**Solution**: Increase the `scrape_timeout` in `prometheus.yml` to at least 120 seconds. Speedtests can take 30-60+ seconds to complete.

```yaml
scrape_configs:
  - job_name: "speedtest"
    scrape_timeout: 120s  # Important!
```

### Datasource Not Found Error (Templating Failed)

**Symptom**: Error message: "Failed to upgrade legacy queries Datasource [UID] was not found" when importing dashboard.

**Cause**: Dashboard JSON contains hardcoded datasource UID that doesn't exist in the new Grafana instance.

**Solution**: The dashboard JSON in this repository has been fixed to use portable datasource references. Make sure you:

1. **Use the fixed dashboard** from this repository (`speedtest-dashboard.json`)
2. **Ensure Prometheus datasource is configured** in Grafana (should be auto-provisioned from `grafana-provisioning/datasources/datasource.yml`)
3. **Set Prometheus as default datasource** if importing manually:
   - Go to Configuration → Data Sources
   - Select Prometheus
   - Click "Set as default"

If you exported the dashboard from another Grafana instance and get this error, you can fix it by:

```bash
# Remove hardcoded UID references (already done in this repo's dashboard)
python3 << 'PYTHON'
import json

with open('speedtest-dashboard.json', 'r') as f:
    data = json.load(f)

dashboard = data['dashboard']

def fix_datasource_refs(obj):
    if isinstance(obj, dict):
        if 'datasource' in obj and isinstance(obj['datasource'], dict):
            if 'uid' in obj['datasource']:
                obj['datasource'] = {"type": "prometheus"}
        for key, value in obj.items():
            fix_datasource_refs(value)
    elif isinstance(obj, list):
        for item in obj:
            fix_datasource_refs(item)

fix_datasource_refs(dashboard)

# Fix templating datasource references
if 'templating' in dashboard:
    for var in dashboard['templating'].get('list', []):
        if 'datasource' in var and isinstance(var['datasource'], dict):
            if 'uid' in var['datasource']:
                var['datasource'] = {"type": "prometheus"}

with open('speedtest-dashboard.json', 'w') as f:
    json.dump(data, f, indent=4)

print("Fixed datasource references")
PYTHON
```

### Container Shows "unhealthy" Status

**Symptom**: `docker ps` shows speedtest-exporter as unhealthy.

**Note**: The container may show as "unhealthy" but still work correctly. Check:
- Metrics endpoint: `curl http://localhost:9798/metrics`
- Prometheus targets page: http://localhost:9090/targets

If metrics are accessible and Prometheus can scrape, the system is working correctly.

### Check Service Logs

```bash
# Speedtest exporter logs
docker logs speedtest-exporter

# Prometheus logs
docker logs prometheus

# Grafana logs
docker logs grafana
```

### Verify Metrics

Check if metrics are being generated:
```bash
curl http://localhost:9798/metrics | grep speedtest
```

Check if Prometheus has data:
```bash
curl 'http://localhost:9090/api/v1/query?query=speedtest_up'
```

### Restart Services

If you need to restart services:
```bash
docker-compose restart
# or restart individual services
docker restart speedtest-exporter
docker restart prometheus
docker restart grafana
```

## File Structure

```
grafana-speedtest/
├── docker-compose.yml          # Docker Compose configuration
├── prometheus.yml              # Prometheus scrape configuration
├── speedtest-dashboard.json    # Grafana dashboard JSON (optional)
├── README.md                   # This file
├── export_dashboard.md         # Dashboard export instructions
└── grafana-provisioning/
    ├── datasources/
    │   └── datasource.yml      # Prometheus datasource config
    └── dashboards/
        └── dshboard.yml        # Dashboard provisioning config
```

## Metrics Exposed

The speedtest exporter exposes the following Prometheus metrics:

- `speedtest_up`: Status of the exporter (1 = up, 0 = down)
- `speedtest_server_id`: Speedtest.net server ID used
- `speedtest_download_bits_per_second`: Download speed in bits/second
- `speedtest_upload_bits_per_second`: Upload speed in bits/second
- `speedtest_ping_latency_milliseconds`: Ping latency in milliseconds
- `speedtest_jitter_latency_milliseconds`: Jitter in milliseconds

## Customization

### Change Scrape Interval

Edit `prometheus.yml`:
```yaml
scrape_configs:
  - job_name: "speedtest"
    scrape_interval: 10m  # Change to 10 minutes
```

Then restart Prometheus:
```bash
docker restart prometheus
```

### Change Dashboard Refresh Rate

In Grafana:
1. Open the dashboard
2. Click the refresh interval dropdown (top right)
3. Select desired interval (e.g., 5m, 10m, 30m)

### Add More Dashboards

Place dashboard JSON files in a directory and update `grafana-provisioning/dashboards/dshboard.yml` to point to that directory.

## Notes

- Speedtests run every time Prometheus scrapes the exporter, which happens every 5 minutes by default
- Each speedtest can take 30-60+ seconds depending on your connection
- Data retention: Prometheus defaults to 15 days of data retention
- The speedtest exporter uses Speedtest.net's service; ensure you comply with their Terms of Use

## License

This project uses the speedtest-exporter from [MiguelNdeCarvalho/speedtest-exporter](https://github.com/MiguelNdeCarvalho/speedtest-exporter).

Speedtest.net's service is subject to their Terms of Use, EULA, and Privacy Policy:
- https://www.speedtest.net/about/eula
- https://www.speedtest.net/about/terms
- https://www.speedtest.net/about/privacy

## Support

For issues related to:
- **Speedtest Exporter**: Check the [upstream repository](https://github.com/MiguelNdeCarvalho/speedtest-exporter)
- **Prometheus**: See [Prometheus documentation](https://prometheus.io/docs/)
- **Grafana**: See [Grafana documentation](https://grafana.com/docs/)

## Contributing

Feel free to submit issues or pull requests to improve this monitoring setup!

