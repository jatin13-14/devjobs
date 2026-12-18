# Free demo deployment

This setup is for sharing a low-traffic demo using provider free tiers. Free
tiers and quotas can change; none of these providers guarantees that the service
will remain free forever. Do not store real applicant data or resumes here.

## Services

- Cloudflare Pages serves the React/Vite app from `frontend/`.
- Render runs Django from `backend/` using the free web-service plan and the
  repository's `render.yaml` Blueprint.
- Neon supplies PostgreSQL. The repository is linked to the owner's existing
  Neon project and currently selects its `production` branch, which is expected
  to be empty for this demo.
- Upstash supplies Redis for Django's production login throttling.
- Resume files use `/tmp/devjobs-private-resumes` on the Render instance. This
  path is private to Django but ephemeral: files can disappear when Render
  restarts or spins the service down. Use only synthetic resume files in this
  demo. Durable private object storage is a separate production requirement.

The Render start command runs `manage.py migrate --noinput` before Gunicorn.
This is intended for the single-instance demo service and its initially empty
database. Do not reuse this deployment shortcut as a production migration
process.

The hash-locked production requirements explicitly pin Gunicorn's `packaging`
dependency so Render can install the complete dependency closure with
`--require-hashes` in a clean build environment.

## Deploy

1. Push the reviewed repository branch to GitHub. Do not push local environment
   files or secrets.
2. In Neon, copy the TLS-enabled pooled PostgreSQL URL for the linked project's
   `production` branch. Add it to Render as the secret `DATABASE_URL`. The local
   CLI wrote URLs to the ignored root `.env`; never commit or paste those values.
3. Create a free Upstash Redis database. Add its `rediss://` connection URL to
   Render as `DJANGO_CACHE_URL`.
4. In Render, create a Blueprint from this repository and apply `render.yaml`.
   Set `DJANGO_ALLOWED_HOSTS` to the generated API hostname only, without
   `https://` or a port. Keep the generated `DJANGO_SECRET_KEY` secret.
5. Create a Cloudflare Pages project connected to the same repository. Set the
   project root directory to `frontend`, build command to `npm run build`, and
   output directory to `dist`. Set `VITE_API_BASE_URL` to
   `https://<render-api-host>/api/v1` before the build.
6. After Cloudflare gives the site its `*.pages.dev` hostname, add that exact
   HTTPS origin to both `CORS_ALLOWED_ORIGINS` and `CSRF_TRUSTED_ORIGINS` in
   Render. Save the variables and redeploy both services.
7. Check `https://<render-api-host>/api/v1/health/` and
   `https://<render-api-host>/api/v1/ready/`, then register synthetic candidate
   and recruiter accounts and create sample job data for the client demo.

The frontend API URL is compiled into the Vite bundle, so changing it requires
rebuilding/redeploying the Pages site. The free Render backend sleeps after
inactivity; its first request may take about a minute to wake it. Neon and
Upstash impose monthly free quotas. Watch provider usage pages and do not add
billing methods unless you are prepared to monitor any paid usage.

## Free-tier limits and production boundary

Render's free web service has 750 shared instance hours per workspace each
month, sleeps after 15 idle minutes, and has an ephemeral filesystem. Do not use
Render's free PostgreSQL database for this setup; it expires after 30 days. Neon
and Upstash free quotas are independent of Render. Cloudflare Pages and its
build quotas are also subject to Cloudflare's current terms.

This demo configuration does not provide durable resume storage, managed
backups, a rehearsed restore, an availability commitment, or a guarantee that
provider pricing and free allowances will remain unchanged. See
[`PRODUCTION_DEPLOYMENT.md`](PRODUCTION_DEPLOYMENT.md) and
[`M11_STORAGE_VERIFICATION.md`](M11_STORAGE_VERIFICATION.md) before accepting
real users or applicant documents.
