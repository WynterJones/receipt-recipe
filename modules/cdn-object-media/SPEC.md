# Module: `cdn-object-media`

*Requires: `P0` (Media Adapter).*

Replaces local disk media storage (`DATA_DIR/media`) with content-addressed external object storage (S3, Cloudflare R2, or Bunny Storage + CDN) so your Receipt app server stays small and stateless across redeploys.

---

## 1. Configuration (Vendor-Agnostic)

Read storage settings strictly from environment variables (never hardcode personal bucket names or credentials):

- `MEDIA_BACKEND=cdn-object`
- `MEDIA_STORAGE_ENDPOINT` (S3/R2 endpoint or Bunny Storage zone URL)
- `MEDIA_BUCKET` (bucket or storage zone name)
- `MEDIA_ACCESS_KEY` / `MEDIA_SECRET_KEY` (or `MEDIA_API_KEY` for Bunny)
- `MEDIA_PUBLIC_BASE_URL` (e.g. `https://cdn.example.com/receipt`)

---

## 2. Content-Addressed Upload Contract

1. Validate MIME type (`png`, `jpeg`, `webp`, `gif`), magic bytes, and `<= 5 MB` decoded limit *before* uploading.
2. Compute `sha256` hex digest (`hash16 = sha256.slice(0, 16)`) and storage key `media/<hash16>.<ext>`.
3. If `media` table already records `sha256`, skip the remote PUT and reuse `public_url` (zero duplicate bandwidth).
4. Upload with:
   - `Content-Type`: verified image MIME
   - `Cache-Control: public, max-age=31536000, immutable`
   - `X-Content-Type-Options: nosniff`
5. Store `<MEDIA_PUBLIC_BASE_URL>/media/<hash16>.<ext>` in the normalized receipt payload and add `<MEDIA_PUBLIC_BASE_URL>` origin to `Content-Security-Policy` `img-src`.
6. Apply the same storage adapter to generated `1200×630` OG PNG cards (`og/<slug>.png`) so Slack crawlers hit the CDN directly.
