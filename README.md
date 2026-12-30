# OnlyDashboard

Serve this folder locally with `python3 -m http.server 8000 --bind 127.0.0.1` and open http://127.0.0.1:8000. The chart needs network access for its external script.

The dashboard first requests `./final_report.json`. If unavailable, it displays sample data. Use **Load final_report.json** to select a trusted report manually. Keep private reports out of public hosting and version control.

## Minimal example

```json
{
  "meta": {"generated": "2026-01-01T12:00:00Z"},
  "summary": {"total_assets_scanned": 1, "total_findings": 1, "total_services_detected": 0},
  "assets": [{"ip":"192.0.2.1","hostname":"example","open_ports":[],"services":[]}],
  "findings": [{"id":"F-01","title":"Example finding","severity":"Low","host":"192.0.2.1","description":"Training example","remediation":"Review the example"}],
  "attack_path": []
}
```

Use Critical, High, Medium or Low for severity. The optional summary supplies counts and an overall_risk_rating. Dates come from meta.vuln_check_generated or meta.generated. To test recovery, load the example and then a report with empty assets and findings arrays and no metadata. The earlier date and totals should disappear.
