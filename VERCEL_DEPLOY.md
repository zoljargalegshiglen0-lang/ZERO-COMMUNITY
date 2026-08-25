# ZERO website — Vercel deploy

1. Create a free Vercel account and choose **Add New > Project**.
2. Upload/import this project (GitHub is the easiest route).
3. Framework Preset should detect **Next.js** automatically.
4. Build Command: `npm run build`
5. Install Command: `npm install`
6. Add Environment Variable:
   - `ZERO_ADMIN_PASSWORD` = your admin password
7. Deploy.
8. Vercel gives a free `*.vercel.app` URL automatically.

## Important

The public site, admin login, catalog API and all read-only pages work on Vercel.
`data/staff.json` is bundled and can be read, but Vercel Functions cannot persist writes to the project filesystem. Therefore Staff add/delete is intentionally blocked on Vercel instead of crashing. To make staff editing persistent later, connect a database/object store and replace the JSON write layer.

Do not upload your old `.env` file. Configure secrets in Vercel Environment Variables instead.
