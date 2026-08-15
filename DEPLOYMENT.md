# Portfolio Deployment Rule

Whenever this portfolio is updated, remind Sazid that the production deployment target is Cloudflare Pages.

Use the following deployment configuration:

- Repository: `ksazid/sazid-portfolio`
- Production branch: `main`
- Build command: `npm run build`
- Build output directory: `dist`
- Cloudflare Pages project: `sazid-portfolio`

Preferred production instruction:

> Deploy `ksazid/sazid-portfolio` to Cloudflare Pages using `main`, `npm run build`, output `dist`.

If Cloudflare Git integration is active, pushes to `main` should trigger the production deployment automatically. When making portfolio changes, verify the Cloudflare deployment after the push and surface any deployment failure instead of assuming production updated successfully.
