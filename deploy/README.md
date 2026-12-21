# Cloudflare release

The Cloudflare website workflow builds Astro, uploads a static version of
`ryanjwessel-com`, verifies it on `workers.dev`, and promotes that exact
version from `master`. Pull requests are validated by the existing CI workflow.
The existing Vercel build still works as a fallback.

1. In the Cloudflare account for `ryanjwessel.com`, create the
   `ryanjwessel-com` Worker if it does not exist and enable its `workers.dev` subdomain and
   version preview URLs. Leave the public domains pointing to Vercel.
2. Add the Actions secret `CLOUDFLARE_API_TOKEN` (account-scoped Workers Scripts
   Edit) and Actions variable `CLOUDFLARE_ACCOUNT_ID` to this repository.
   Run **Cloudflare website** on `master` and check the candidate URL in the run
   summary.
3. Save the existing Vercel DNS targets. Attach `ryanjwessel.com` as the
   Worker's Custom Domain and preserve the `www.ryanjwessel.com` → apex 307
   redirect in Cloudflare, including the path and query. Don't modify other
   subdomains. Set `CLOUDFLARE_LIVE=true` and rerun the workflow to verify the
   deployed revision, work page, and redirect.
4. Keep Vercel available until the new deployment is verified. If cutover
   fails, remove the new binding/redirect and restore the saved DNS routing.
   For subsequent code regressions, roll back to the last good Worker version.
