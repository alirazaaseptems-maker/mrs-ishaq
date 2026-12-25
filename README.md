# Shahnaz Foundation website

A fast static website (no build step). Files:

- `index.html` – the whole site
- `logo.svg`, `logo.png` – logo and site icon
- `vercel.json` – small Vercel settings (security headers, caching)

## Contact details

WhatsApp and SadaPay donations use +92 304 4573944. To change the WhatsApp number, edit `const WHATSAPP = '923044573944';` near the bottom of `index.html` (international format, digits only), and update the two places that show the number as text.

## Deploy to Vercel (project name: shahnaz-foundation)

Name the project `shahnaz-foundation` so the address is shahnaz-foundation.vercel.app (if that name is taken, Vercel suggests a close one).

Option 1, from GitHub (recommended):
1. Push this folder to a GitHub repository named `shahnaz-foundation`.
2. In Vercel, Add New > Project, import that repository.
3. Framework Preset "Other", no build command. Click Deploy.

Option 2, from the terminal:
```
npm i -g vercel
cd website
vercel --prod --name shahnaz-foundation
```

To use your own domain later, open the project in Vercel, go to Settings > Domains and add it.

## Preview locally

```
cd website
python3 -m http.server 8000
```
Then open http://localhost:8000
