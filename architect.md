# architect.md — pbix-diagnostic

Power BI `.pbix` dosyalarını analiz eden çok kiracılı (multi-tenant) SaaS. Canlı: pbixdia.powerbi.com.tr

- Giriş noktası: kökteki `main.py` (`uvicorn main:app`)
- Uç noktalar: `app/api/` altında (`POST /jobs/upload`, `GET /jobs/{job_id}/status`, `GET /reports/{job_id}`)
- Canlıda Docker: `pbixdia-web` (127.0.0.1:8004), `pbixdia-worker`, `pbixdia-redis`. systemd birimleri pasif.
- Veritabanı göçleri: `alembic/`
- Ayrıntı: `ARCHITECTURE.md`
