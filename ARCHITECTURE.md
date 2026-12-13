# HeartRate Architecture

CLI that ingests Fitbit heart-rate exports from Google Takeout, then writes CSV and JSON and generates graphs.

```
Takeout JSON ──► Go: parse → export (CSV/JSON) ──► Python (matplotlib) graph.py ──► PNG graphs
```

**Skills shown:** CLI design (flags, spinner UX), Go and Python interop, personal data tooling.
