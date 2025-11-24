# How to Export Grafana Dashboard JSON

## Method 1: Via Grafana Web UI (Easiest - No credentials needed)

1. **Open Grafana** in your browser:
   ```
   http://localhost:3000
   ```

2. **Navigate to your dashboard** (the Speedtest-Exporter dashboard)

3. **Open Dashboard Settings**:
   - Click the **gear icon** (⚙️) in the top right corner of the dashboard

4. **Export JSON**:
   - Click **"JSON Model"** in the left sidebar
   - You'll see the complete dashboard JSON
   - Either:
     - **Copy all the JSON** (Ctrl+A, Ctrl+C) and save it to a file
     - Or use the **"Save to file"** button if available
     - Or use **Ctrl+S** to download the JSON

5. **Save the file**:
   ```bash
   # Paste the JSON into a file
   nano dashboard.json
   # or
   vim dashboard.json
   ```

---

## Method 2: Via Grafana REST API

### Step 1: Find the Dashboard UID

First, you need to find your dashboard's UID. You can see it in the dashboard URL:
```
http://localhost:3000/d/-fs18ztMz/speedtest-exporter-dashboard
                                         ^^^^^^^^^^
                                         This is the UID
```

Or search via API:
```bash
curl -u admin:admin http://localhost:3000/api/search?query=speedtest
```

### Step 2: Export the Dashboard

Replace `DASHBOARD_UID` with your actual UID:

```bash
# Export dashboard JSON
curl -u admin:admin http://localhost:3000/api/dashboards/uid/-fs18ztMz | \
  python3 -m json.tool > dashboard.json

# Or using jq (if installed)
curl -u admin:admin http://localhost:3000/api/dashboards/uid/-fs18ztMz | \
  jq '.dashboard' > dashboard.json
```

### Alternative: List all dashboards first

```bash
# List all dashboards
curl -u admin:admin http://localhost:3000/api/search?type=dash-db | \
  python3 -m json.tool

# Then export the one you want using its UID
```

---

## Method 3: Using Docker Exec (If running in container)

If you need to access Grafana from within the container:

```bash
# Access Grafana container
docker exec -it grafana bash

# Install curl if needed
apk add curl  # For Alpine-based images
# or
apt-get update && apt-get install -y curl  # For Debian-based images

# Then use the API methods above
```

---

## Quick Export Command (Using the UID from your logs)

Based on your Grafana logs showing UID `-fs18ztMz`, you can run:

```bash
curl -u admin:admin http://localhost:3000/api/dashboards/uid/-fs18ztMz | \
  python3 -m json.tool > speedtest-dashboard.json
```

**Note**: Replace `admin:admin` with your actual Grafana username and password.

---

## Troubleshooting

### If you get authentication errors:

1. **Check default credentials**: Grafana default is `admin:admin`
2. **Reset password**: If you've changed it and forgotten, you may need to reset it
3. **Use API key**: You can create an API key in Grafana and use it:
   ```bash
   curl -H "Authorization: Bearer YOUR_API_KEY" \
     http://localhost:3000/api/dashboards/uid/-fs18ztMz
   ```

### If you get "dashboard not found":

- Verify the UID is correct (check the dashboard URL)
- Make sure you're logged in to Grafana
- Try listing all dashboards first to see available UIDs

---

## After Export

Once you have the JSON file, you can:
- **Edit it** to fix gauge queries
- **Share it** with others
- **Import it** to another Grafana instance
- **Version control it** in git
- **Provision it** automatically by placing it in the provisioning directory

