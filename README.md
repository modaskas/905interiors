# 905 Auto Interiors — website

Static site: `index.html` + `assets/img/`. No build step, no server.

## Before you go live (5 minutes)
Open `index.html` in any text editor and search for:
1. `5195550123` → your real phone number (used for Text / Call buttons).
2. `905autointeriors` → your Instagram handle.
3. `YOUR_ACCESS_KEY_HERE` → your free Web3Forms key (get it at web3forms.com by entering your email).
   Prefer Formspree? Follow the comment right above the form.

Swap photos: replace the files in `assets/img/` with your own using the same names
(`before.jpg` / `after.jpg` from the same angle; gallery tiles are explained in the comment above the Portfolio section).

## Deploy free today (Netlify — easiest)
1. Go to https://app.netlify.com/drop and sign up (free).
2. Drag the whole `905-auto-interiors` folder onto the page.
3. You get a live link like `your-site.netlify.app`. Rename it under Site configuration → Change site name.

**Vercel alternative:** push the folder to a GitHub repo, then at vercel.com → Add New → Project → import the repo → Deploy (no settings needed).
**Cloudflare Pages:** Workers & Pages → Create → Pages → Upload assets → drop the folder.

## Add a custom .ca / .com domain later
1. Buy the domain (e.g. Cloudflare, Namecheap, Porkbun).
2. In Netlify: Domain management → Add a domain → type it. (Vercel: Project → Settings → Domains.)
3. Add the DNS records they show you at your registrar (or switch nameservers to Netlify). HTTPS is issued automatically.
All links in the site are relative, so no code changes are needed.
