# Neffi Bathla — Portfolio

A responsive React and Vite portfolio for Neffi Bathla. Professional content lives in `src/data/`; update those files to maintain the page without editing components. The FIS end date is controlled by `fisEndDate` in `src/data/profile.js` and defaults to “Present” until confirmed.

## Local development

```bash
npm install
npm run dev
```

Create a production bundle with `npm run build`; preview it locally with `npm run preview`.

## Replaceable assets

- Put the actual PDF at `public/resume/Neffi-Bathla-Resume.pdf`. The navigation and hero download buttons and the view link use the configured path in `src/data/profile.js`. If it is absent, the page shows a friendly message.
- The current profile image is `public/images/profile-neffi.png`. Replace it or change `profileImage` in `src/data/profile.js`. A designed initials placeholder is shown when the file is unavailable.
- Project visuals are CSS illustrations, not fabricated project screenshots. They can be replaced with actual assets when available.

## Deployment to EC2 with Nginx

Build with `npm run build`, then copy the contents of `dist/` to the Nginx document root (commonly `/var/www/neffi.in`). Include the PDF and profile image in `public/` before building if they are ready. Configure the Nginx server block for `neffi.in` and `www.neffi.in`, serve the site over HTTPS, and set `try_files $uri $uri/ /index.html;` so anchor navigation and any future client routes resolve. Point DNS at the EC2 host and configure TLS with your certificate provider. Nginx can serve the static Vite bundle directly; no Node server is needed in production.

## Notes

The contact form opens a prefilled `mailto:` message and does not claim to send through a backend. The certification cards preserve supplied IDs and intentionally omit verification links because none were provided. No resume PDF or real photograph was present in the source workspace.
