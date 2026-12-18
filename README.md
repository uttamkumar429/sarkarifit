# FormReady India — 2026 Govt Exam Form & Document Resizer Hub

**Live Demo:** https://formready-india-steel.vercel.app

A **100% browser-based, privacy-first SaaS web app** that helps Indian competitive exam aspirants resize photos, clean up smartphone-captured signatures, merge & compress certificate PDFs under strict KB limits, print passport photo sheets, and bundle everything into a single ZIP — with **zero server uploads**.

## Key Features
- **Verified 2026 Exam Presets:** SSC (CGL/CHSL/GD/MTS/CPO/JE), UPSC, Railway RRB (NTPC/ALP/Group D), IBPS & SBI Bank (Photo, Signature, Left Thumb, Handwritten Declaration), BPSC, NEET UG & JEE Main (NTA), CTET, India Post GDS, UPPSC, plus Custom mode.
- **Exact-KB Compression Engine:** Uses binary search on JPEG/WebP quality to preserve maximum sharpness inside target `[minKB, maxKB]` limits.
- **Smart JPEG Minimum-Size Padding:** Safely injects valid JPEG `COM` (`0xFF 0xFE`) header segments when a small signature (e.g., RRB `140×60 px`) compresses below strict minimums (`30–49 KB`).
- **Signature Paper Cleanup:** Pixel-level luminance thresholding whitens gray mobile-camera shadows and darkens pen ink.
- **Name & Date-of-Photo (DOP) Stamp:** Optional white strip overlay with uppercase name and date.
- **PDF Tools (Image → PDF & Compressor):** Merge marksheets/certificates using `jsPDF` with iterative scaling & compression to hit exact targets (`BPSC ≤ 150 KB`, `RRB ≤ 400 KB`, `IBPS ≤ 500 KB`).
- **Bulk Exam Kit ZIP Download:** Bundle resized photos, signatures, printable sheets, and PDFs into one `.zip` archive via `JSZip`.
- **Hindi / English (`EN | हिं`) UI Toggle:** Instant bilingual interface for nationwide accessibility.
- **Printable Passport Photo Sheet Maker:** Generates `4×6` (6 photos) or `A4` (12 / 24 photos) sheets with dashed cut lines.
- **PWA-Ready & SEO Configured:** Includes `manifest.json`, `sw.js`, `robots.txt`, `sitemap.xml`, and `vercel.json`.

## Tech Stack
- **Frontend:** HTML5, Vanilla ES6 JavaScript, Tailwind CSS
- **Processing Engines:** HTML5 Canvas API, `jsPDF` (PDF generation), `JSZip` (client-side ZIP bundling)
- **Icons:** Lucide Icons
- **Hosting:** Static zero-backend architecture (free tier on Vercel, Cloudflare Pages, or Netlify)

## Project Structure
```text
formready-india/
├── index.html       # Clean semantic HTML + SEO metadata + PWA registration
├── styles.css       # Custom UI styles, checker background & animations
├── app.js           # Exam presets, Canvas resizer, PDF compressor & ZIP kit
├── icon.svg         # App icon & favicon
├── manifest.json    # PWA web app manifest
├── sw.js            # Service Worker for app-shell caching
├── robots.txt       # Search engine crawler instructions
├── sitemap.xml      # Google Search Console sitemap
├── vercel.json      # Security & caching headers for Vercel
└── README.md        # Documentation & deploy guide
```

## Deploy Live in 2 Minutes (Free)

### Option 1: Vercel (Recommended)
1. Push this folder to a new GitHub repository (e.g., `formready-india`).
2. Visit `https://vercel.com`, sign in with GitHub, and click **Add New → Project**.
3. Select your `formready-india` repository and click **Deploy** (no build command needed; static output).
4. Once live, replace `https://formready-india.vercel.app/` inside `robots.txt` and `sitemap.xml` with your actual domain and redeploy.

### Option 2: Netlify Drop (No Git Required)
1. Visit `https://app.netlify.com/drop`.
2. Drag and drop this unzipped `formready-india/` folder onto the page.
3. Your site goes live immediately with free HTTPS.

### Option 3: Cloudflare Pages
1. Go to Cloudflare Dashboard → **Workers & Pages → Create → Pages → Connect to Git**.
2. Choose `formready-india` and deploy with default static settings.

## Resume Bullet Points (Copy-Paste Ready)
- **FormReady India (Live SaaS Utility):** Engineered a zero-upload, privacy-first exam document studio using HTML5 Canvas, jsPDF, and JSZip supporting 9+ Indian exam presets with bilingual (`EN/HI`) UI and PWA installability.
- Implemented a **binary-search JPEG/WebP compression algorithm** and standard **JPEG COM (`0xFF 0xFE`) header padding** to guarantee strict portal file-size compliance (e.g., Railway RRB `30–49 KB` signatures) with zero image distortion.
- Built client-side **signature shadow-removal thresholding**, multi-page certificate **PDF compression** (`≤ 150 KB`), and **bulk ZIP bundling** on a $0-cost static edge architecture.

## License
MIT License — free to customize, deploy, and showcase in your portfolio.
