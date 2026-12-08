# Security Research Portfolio — Bhavya Malhotra

Static, mobile-responsive website. No dependencies, build process, API keys or backend.

## Publish on GitHub Pages
1. Review every record in `data.json`. The three starter records are anonymized from your described research history, not independently verified. Remove or update any record you cannot disclose even anonymously.
2. Create a public GitHub repository named `security-portfolio` (or `<your-username>.github.io` for a root site). Upload all files from this ZIP to its root. Include `.nojekyll` if your uploader supports hidden files.
3. Repository Settings → Pages → Build and deployment → Source: Deploy from a branch → main → /(root) → Save. Open the URL GitHub provides. A project site normally uses `https://<username>.github.io/security-portfolio/`.
4. Add the URL to your resume and LinkedIn Featured section.

## Update your records
Edit `data.json` using GitHub's file editor. Copy an existing record, give it a unique ID, and use valid JSON (no trailing commas). Allowed values:
- `status`: Confirmed, Pending, Duplicate, Rejected.
- `severity`: Critical, High, Medium, Low, Informational, Unassessed.
- `reward`: Paid, Unpaid, Not disclosed. Use Unpaid only when no reward was issued, not when payment is still pending. Use Not disclosed for unknown, pending or confidential reward information.
- `recognition`: true only for actual recorded recognition; otherwise false.
- `evidenceUrl`: optional HTTPS link to publicly authorized evidence only.
- `amount`: optional display string, e.g. $100, only for received rewards allowed to be disclosed. Mixed currencies are not summed.
- `date`: optional public-safe date string.

The dashboard updates automatically. Pending, duplicate and rejected records are excluded from confirmed totals. Paid and recognition metrics count records, not total money or unique awards.

Set `profile.github` to your public GitHub URL. For a resume link, add a publication-safe PDF and set `profile.resume` to `resume.pdf` (or an HTTPS URL). Set `profile.email` only if you want it public. LinkedIn is prefilled from your previously shared profile; verify it before publishing.

## Preview locally
Open PowerShell in this folder and run `python -m http.server 8000` (or `py -m http.server 8000`), then browse to http://localhost:8000. Double-clicking index.html will not reliably load JSON due to browser file restrictions. The separately provided offline HTML preview is self-contained, but use the ZIP files for deployment.

## Privacy and accuracy
Everything in a public repository, including JSON and commit history, is public. Do not include private reports, exploit PoCs, ticket IDs, private emails, screenshots, secrets or nonpublic company details. Check each program's disclosure policy, even for anonymized records. Maintain a separate private tracker. Do not claim a reward, confirmation, severity or CVE without evidence. The starter records and project description are based on self-reported history and need your review before publication. No resume, GitHub profile URL, public acknowledgement URLs or bounty amounts were supplied, so these fields are blank.
