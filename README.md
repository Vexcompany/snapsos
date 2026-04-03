# Pagaska Downloader v2 — Vercel Edition

Full scraping (axios + cheerio), no Puppeteer, no Supabase, siap deploy ke Vercel.

## Kenapa tidak perlu Supabase?

Downloader ini **tidak menyimpan file** ke server. Cara kerjanya:
1. User kirim URL → backend scrape situs ketiga → dapat **link langsung** ke file di server aslinya
2. Link itu dikembalikan ke user → browser user langsung download dari sumber asli
3. File tidak pernah melewati/disimpan di server kita

Jadi Supabase / storage tidak diperlukan. ✅

## Struktur

```
pagaska-vercel/
├── pages/
│   ├── index.js              ← Frontend (React)
│   └── api/
│       ├── health.js         ← GET /api/health
│       └── download/
│           └── index.js      ← GET/POST /api/download?url=...
├── lib/
│   ├── detect.js             ← Deteksi platform dari URL
│   └── scrapers/
│       ├── tiktok.js         ← Engine: SnapTik
│       ├── instagram.js      ← Engine: SaveIG + SnapInsta
│       ├── youtube.js        ← Engine: SaveTube + Flvto
│       ├── facebook.js       ← Engine: GetVidFB + FDownload
│       ├── twitter.js        ← Engine: ExpertsPHP + SnapTwitter
│       ├── douyin.js         ← Engine: LoveTik
│       └── appleMusic.js     ← Engine: Aplmate (+ fallback metadata)
├── next.config.js
├── vercel.json               ← maxDuration 30s per function
└── package.json
```

## Deploy ke Vercel

### Cara 1 — GitHub (Recommended)

1. Push folder ini ke GitHub repo baru
2. Buka https://vercel.com → New Project → Import repo
3. Vercel auto-detect Next.js, langsung klik **Deploy**
4. Selesai! Dapat URL: `https://namamu.vercel.app`

### Cara 2 — Vercel CLI

```bash
npm install -g vercel
cd pagaska-vercel
npm install
vercel
```

## API Usage

```bash
# GET
curl "https://domain.vercel.app/api/download?url=https://vt.tiktok.com/ZSjXNEnbC/"

# POST
curl -X POST "https://domain.vercel.app/api/download" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://vt.tiktok.com/ZSjXNEnbC/"}'

# Health check
curl "https://domain.vercel.app/api/health"
```

## Response Format

```json
{
  "success": true,
  "platform": "tiktok",
  "data": {
    "type": "video",
    "title": "Judul Video",
    "creator": "nama_akun",
    "thumbnail": "https://...",
    "medias": [
      { "quality": "No Watermark", "type": "video", "url": "https://..." },
      { "quality": "Version 2",    "type": "video", "url": "https://..." }
    ]
  },
  "timestamp": "2026-04-03T..."
}
```

## Catatan Penting

| Platform     | Engine       | Limit Vercel |
|-------------|--------------|--------------|
| TikTok      | SnapTik      | 30s ✅       |
| Instagram   | SaveIG       | 30s ✅       |
| YouTube     | SaveTube+Flvto | 30s ✅    |
| Facebook    | GetVidFB     | 30s ✅       |
| Twitter/X   | ExpertsPHP   | 30s ✅       |
| Douyin      | LoveTik      | 30s ✅       |
| Apple Music | Aplmate*     | 30s ⚠        |

*Apple Music butuh Turnstile token. Jika scrape gagal, akan fallback ke metadata saja (tanpa link download).

## Kenapa tidak ada Puppeteer?

Vercel Serverless Functions **tidak support Puppeteer** karena:
- Tidak ada Chrome binary
- Memory limit 1GB
- Tidak ada akses filesystem persisten

Semua scraper di sini menggunakan **axios + cheerio** saja (HTTP request + HTML parsing). ✅
