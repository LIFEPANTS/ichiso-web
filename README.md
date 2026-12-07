# Ichiso AB Corporate Website

Minimal corporate website for **Ichiso AB** (`Org.nr 559612-2845`), configured for **GitHub Pages** on `ichiso.se`.

## 1. Deploy to GitHub Pages

1. Create a public GitHub repository (for example, `ichiso-web`) under your GitHub account.
2. Push this local repository:
   ```powershell
   git remote add origin https://github.com/<your-username>/ichiso-web.git
   git push -u origin main
   ```
3. In GitHub, open **Settings → Pages**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `/ (root)`
   - **Custom domain:** `ichiso.se` (automatically picked up from `CNAME`)
   - Enable **Enforce HTTPS** once DNS propagation completes and the TLS certificate is issued.

## 2. DNS Configuration for `ichiso.se`

In your domain registrar / DNS provider for `ichiso.se`, configure the GitHub Pages apex and `www` records:

| Type | Name | Value |
| --- | --- | --- |
| `A` | `@` | `185.199.108.153` |
| `A` | `@` | `185.199.109.153` |
| `A` | `@` | `185.199.110.153` |
| `A` | `@` | `185.199.111.153` |
| `AAAA` | `@` | `2606:50c0:8000::153` |
| `AAAA` | `@` | `2606:50c0:8001::153` |
| `AAAA` | `@` | `2606:50c0:8002::153` |
| `AAAA` | `@` | `2606:50c0:8003::153` |
| `CNAME` | `www` | `<your-username>.github.io` |

## 3. Adding `ichiso.com` Later

Once `ichiso.com` is registered:
- **Option A (Recommended — redirect `.com` to `.se`):** Add a 301 redirect in Cloudflare Redirect Rules (or your registrar) from `ichiso.com/*` and `www.ichiso.com/*` to `https://ichiso.se/$1`.
- **Option B (Make `.com` the primary domain):** Update `CNAME` to `ichiso.com`, update the canonical/OG URLs in `index.html`, and redirect `ichiso.se` to `https://ichiso.com`.

## 4. Adding Email & VAT Number Later

Open `index.html` and edit `ICHISO_CONFIG` near the top of the `<script>` block:

```js
const ICHISO_CONFIG = {
  email: "contact@ichiso.se",
  vatNumber: "SE559612284501"
};
```

Commit and push to `main`—the **Contact** and **VAT Number** rows in the Company Information section (and the footer email link) will automatically appear in both English and Swedish.

> **Note for Apple Developer Program & Google Play Console:**
> Both enrollment flows expect an active organization email on your custom domain (e.g., `contact@ichiso.se` via Google Workspace) and matching company details (`Ichiso AB`, `559612-2845`, `ichiso.se`) when verifying your organization and D-U-N-S record.
