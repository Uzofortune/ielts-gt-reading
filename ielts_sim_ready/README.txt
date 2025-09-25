IELTS CBT Reading Simulator - Ready to Host
===========================================

Files:
- index.html : single-file React + Babel demo. Open directly in modern browsers.
  It implements a strict 60-minute GT-reading simulator, autogenerates questions, auto-submits and downloads a review file.

How to host:
1) GitHub Pages (quick):
   - Create a new GitHub repository.
   - Upload index.html to the repository root.
   - In repo Settings -> Pages -> select branch 'main' and folder '/ (root)' -> Save.
   - After a minute your site will be at https://<username>.github.io/<repo-name>/

2) Netlify (drag & drop):
   - Go to https://app.netlify.com/drop
   - Drag and drop the index.html file
   - Netlify will provide a public URL.

3) Vercel:
   - Sign in to Vercel and choose 'Import' -> 'Deploy Project' -> link your repo or drag the file.

Notes:
- This demo uses in-browser Babel for JSX transformation (suitable for testing and small demos).
- For production, consider bundling with a build tool (Vite, Create React App) and serving the static build.
- The simulator runs entirely client-side; no server required.

If you'd like, I can:
- Generate a ready-to-upload ZIP (index.html + README) and provide a download link.
- Or guide you step-by-step to deploy to GitHub Pages with screenshots.
