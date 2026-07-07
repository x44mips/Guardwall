<img width="1915" height="935" alt="Ekran görüntüsü 2026-07-07 200431" src="https://github.com/user-attachments/assets/d3ab8b7d-e236-41b0-b2b8-2ed2cf30ddf5" />





🇹🇷 Türkçe
Geçen gün web sitelerimden birine 6 dakikada 3,88 milyon isteklik bir DDoS geldi. Binlerce IP'lik bir botnet.

Origin sunucum bu saldırıyı hiç görmedi.

Aylardır kendi sitelerimi korumak için sıfırdan bir DDoS/bot koruma sistemi geliştiriyorum: GuardWall — kendi ölçeğimde bir "Cloudflare" gibi düşün. Bu saldırı, planlamadığım ama en iyi test oldu: sentinel katmanı 4.639 saldırgan IP'yi kernel seviyesinde (ipset) otomatik banladı, saldırı kendiliğinden söndü, gerçek sunucuya tek bir istek bile ulaşmadı.

Şimdiye kadar inşa ettiklerim:

⚙️ Edge (OpenResty/Lua): TLS sonlandırma + JS/PoW/CAPTCHA challenge sistemi + HMAC clearance token'ları
🧱 İmza tabanlı WAF: SQLi / XSS / path traversal / RCE
🚫 Sentinel: eşik üstü IP'leri L3/L4 kernel'de DROP eden otomatik ban
🤖 Doğrulanmış botlar: Googlebot/Bingbot vb. UA + resmi IP/rDNS ile teyit → SEO engellenmiyor
👥 Çok kiracılı panel (FastAPI + Redis + SQLite), rol/limit izolasyonu
🌍 5 dilli arayüz (TR / EN / 中文 / 日本語 / Русский)
🔒 Non-root, privilege separation, fail-closed tasarım

Stack: OpenResty · Lua · FastAPI · Redis · SQLite · BIND · systemd · ipset

Bir sistemi gerçekten anlamanın en iyi yolu onu yeniden inşa etmek. Reverse proxy, rate limiting, proof-of-work, TLS, DNS delegasyonu… her katmanda "demek böyle çalışıyormuş" dediğim çok an oldu.

Siz böyle bir korumada olmazsa olmaz ne derdiniz? 👇

#cybersecurity #ddos #websecurity #openresty #python #devops #infrastructure


__________________________________________________________________
🇬🇧 English
Last week one of my sites took a DDoS: 3.88 million requests in 6 minutes. A botnet of thousands of IPs.

My origin server never saw a single one of them.

For a while now I've been building a DDoS/bot-protection system from scratch to protect my own sites — think a small-scale Cloudflare, called GuardWall. That attack turned into the best test I never planned: the sentinel layer auto-banned 4,639 attacker IPs at the kernel level (ipset), the flood died on its own, and zero requests reached the origin.

What's in it so far:

⚙️ Edge (OpenResty/Lua): TLS termination + JS/PoW/CAPTCHA challenges + HMAC clearance tokens
🧱 Signature-based WAF: SQLi / XSS / path traversal / RCE
🚫 Sentinel: kernel-level (L3/L4) auto-ban of over-threshold IPs
🤖 Verified bots: Googlebot/Bingbot etc. confirmed via UA + official IP/rDNS → SEO never blocked
👥 Multi-tenant panel (FastAPI + Redis + SQLite) with role/limit isolation
🌍 UI in 5 languages (EN / TR / 中文 / 日本語 / Русский)
🔒 Non-root, privilege separation, fail-closed by design

Stack: OpenResty · Lua · FastAPI · Redis · SQLite · BIND · systemd · ipset

Nothing teaches you a system like rebuilding it. Reverse proxies, rate limiting, proof-of-work, TLS, DNS delegation — so many "oh, that's how it works" moments.

What would you consider a must-have in a setup like this? 👇

#cybersecurity #ddos #websecurity #openresty #python #devops
