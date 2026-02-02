🚀 Features

⚡ Asynchronous Recon Engine (Fast & efficient)

🧬 TLS Fingerprinting (JA3-like / JA4-lite)

🔐 SSL/TLS Certificate Inspection

🌐 HTTP Header & Security Analysis

🧠 Cloudflare / CDN Detection

🎯 Origin IP Exposure Hunting

🔎 Subdomain Enumeration (crt.sh)

🌍 ASN & Network Provider Identification

📊 Risk Scoring Engine

🧱 Clean, Modular & Extensible Codebase

🛠️ What InfraMapper Can Do

InfraMapper helps security researchers:

Identify CDN/WAF protections (Cloudflare, AWS, etc.)

Detect potential origin IP leaks

Fingerprint TLS stacks for infrastructure correlation

Enumerate subdomains via certificate transparency

Assess basic security misconfigurations

Produce structured recon reports quickly

📦 Installation
Requirements

Python 3.9+

Linux / macOS recommended

Install dependencies
pip install httpx dnspython pyOpenSSL ipwhois

▶️ Usage
Basic scan
python3 InfraMapper.py example.com

Enable port scanning
python3 InfraMapper.py example.com --ports

Save results to file
python3 InfraMapper.py example.com -o output.json

📄 Sample Output (Excerpt)
"tls_fingerprint": {
  "tls_version": "TLSv1.3",
  "cipher": ["TLS_AES_256_GCM_SHA384", "TLSv1.3", 256],
  "ja3_like_hash": "f2c6e4b9a0c9..."
}

"risk": {
  "risk_score": 45,
  "risk_level": "MEDIUM",
  "reasons": [
    "Missing CSP",
    "Potential origin IP exposed"
  ]
}

⚠️ Legal Disclaimer

InfraMapper is intended for authorized security testing only.
You must own the target or have explicit written permission to scan it.
The author assumes no liability for misuse or illegal activity.

🧠 Roadmap

Planned future enhancements:

JA3 / JA4 fingerprint clustering

Origin verification via TTL & TCP heuristics

Passive-only bug bounty mode

Executive PDF report generation

Cloud infrastructure fingerprinting (GCP, Azure)

👨‍💻 Author

Security Analyst / Red Team Enthusiast
Built for learning, research, and real-world reconnaissance.

⭐ Support

If you find this project useful:

⭐ Star the repository

🍴 Fork and extend it

🧠 Share ideas or improvements
