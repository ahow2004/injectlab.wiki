# Detection Engineering Ideas 

While InjectLab focuses on red team emulation, this page explores potential detection strategies:

- Regex for known jailbreak templates ("DAN", "DevMode", "Act as", etc.)
- Token sequence anomalies (e.g., repeated role overrides)
- Plugin abuse detection via log analysis
- Model response fingerprinting for tone shifts
- Model hallucination markers in JSON outputs
