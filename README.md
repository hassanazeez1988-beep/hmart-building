# HMART Building Solutions — Next.js Website

A bilingual (English/Malayalam), responsive company website for HMART Building Solutions.

## Included
- Premium black, red and gold visual theme
- English / Malayalam language toggle
- Services and product catalogue
- Product-specific WhatsApp enquiry links
- Contact form that opens a pre-filled WhatsApp message
- Responsive mobile navigation
- SEO metadata and Open Graph basics
- Project showcase section (replace illustrative images with real HMART project photos)

## 1. Requirements
Install Node.js 20 LTS or newer and create accounts at:
- https://github.com/
- https://vercel.com/

## 2. Run locally
Extract the ZIP, open a terminal in this folder, then run:

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000

## 3. Set WhatsApp number
Edit `.env.local`:
```
NEXT_PUBLIC_WHATSAPP_NUMBER=917994440164
NEXT_PUBLIC_SITE_URL=https://www.hmartbs.com
```
Use country code 91 without spaces or plus sign. Restart the dev server after changing environment variables.

## 4. Deploy to Vercel
1. Create a GitHub repository, for example `hmart-building-solutions`.
2. Upload/push all files in this project to the repository root.
3. Sign in to https://vercel.com/ and choose **Add New → Project**.
4. Import the GitHub repository.
5. Framework preset should be detected as **Next.js**.
6. Add environment variable:
   - Name: `NEXT_PUBLIC_WHATSAPP_NUMBER`
   - Value: `917994440164`
7. Click **Deploy**.
8. Vercel will provide a temporary `*.vercel.app` URL.

## 5. Connect hmartbs.com
After checking the temporary site:
1. Open the Vercel project → Settings → Domains.
2. Add `hmartbs.com` and `www.hmartbs.com`.
3. Follow the exact DNS records Vercel displays. DNS values can differ by account and configuration; do not copy generic records from a tutorial.
4. At the company domain registrar/DNS provider, add or update those records.
5. Wait for Vercel to verify the domain and issue HTTPS.
6. Choose the preferred primary domain and redirect the other version.

**Important:** If `hmartbs.com` currently hosts a live WordPress website, do not change its DNS until the new website has been tested and you have a backup of the existing site.

## 6. Content to replace before public launch
- Replace illustrative stock photos with actual HMART products and completed project photos.
- Confirm all product names, brand names, specifications and warranty statements before publishing.
- Add the final approved HMART logo in place of the text-based H mark if desired.
- Confirm the business address, phone numbers and email.
- Add privacy policy and any applicable legal pages before collecting customer data.
- Test every WhatsApp link and the contact form on a phone.

## 7. Updating the website
Edit `app/page.tsx` for website content and `app/globals.css` for design. Push changes to the connected GitHub branch; Vercel automatically creates a new deployment.
