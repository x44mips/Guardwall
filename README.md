
<img width="1915" height="935" alt="Ekran görüntüsü 2026-07-07 200431" src="https://github.com/user-attachments/assets/ded3f9ad-1645-4e9e-ae91-52630affa320" />


GuardWall — Protection Approach & Technologies
Overview
GuardWall is a self-hosted protection layer that shields websites against DDoS and automated bot attacks. All traffic passes through a multi-layered inspection before it ever reaches the real server (origin); only legitimate visitors get through. The origin's IP and infrastructure are kept hidden from the outside world.

Protection Approach — Defense in Depth
GuardWall never relies on a single mechanism; it uses independent, complementary layers. Even if one layer is bypassed, the others remain in effect:

Network-level defense — Excessive and abusive traffic is automatically isolated at a lower level, before it even reaches the application.
Human/bot distinction — Suspicious traffic is subjected to verification steps that real browsers pass easily but that impose a real cost on automated tools. A verified visitor isn't challenged over and over. Multiple verification tiers are available depending on need (from invisible checks to interactive verification).
Web Application Firewall (WAF) — Common attack classes such as SQL injection, XSS, path traversal, and command injection are detected and blocked.
Flexible rule engine — Custom allow/block/challenge policies can be defined based on criteria like country, network, or request patterns.
Protecting legitimate bots — Search-engine crawlers are recognized through a multi-step, spoofing-resistant verification; they are never blocked, so SEO is unaffected.
Adaptive behavior — The system tunes its protection strictness based on attack intensity and rapidly takes abusive sources out of play.
For security reasons, threshold values, the internals of the verification process, and the details of the decision flow are intentionally not disclosed.

Security & Resilience
The management panel runs with least privilege; privileged operations are tightly constrained.
Even if a component fails, the system stays on the safe side — it never falls back to an unprotected state.
Multi-tenant by design: each account sees and manages only its own resources.
Includes automatic HTTPS, an audit log, backup/restore, and live monitoring.
Languages & Technologies
Layer	Technology
Edge / reverse proxy	OpenResty (nginx) + Lua
Management panel & API	Python — FastAPI
Persistent storage	SQLite
Real-time config sync	Redis
Authoritative DNS	BIND9
Network-level blocking	ipset / iptables
Service management	systemd
Client-side verification	JavaScript
UI (multi-language)	HTML / CSS / Jinja2
Automation & setup	Bash
Automatic SSL	Let's Encrypt
Stack: OpenResty · Lua · Python (FastAPI) · Redis · SQLite · BIND · systemd · ipset · JavaScript · Jinja2 · Bash
