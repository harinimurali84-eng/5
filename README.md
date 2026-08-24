# Harini Murali — Portfolio

A single-page portfolio site (`index.html`) built from your CV. No build tools needed — it's plain HTML/CSS/JS.

## Publish it on GitHub Pages (free)

1. **Create a repository.** On GitHub, click **New repository**. Name it `harinimurali.github.io` if you want it at the root of your GitHub username (e.g. `https://harini-murali.github.io`), or any other name (e.g. `portfolio`) if you're fine with a `/portfolio` path in the URL.
2. **Add the file.** In the new repo, click **Add file → Upload files**, drag in `index.html`, and commit.
3. **Turn on Pages.** Go to **Settings → Pages**. Under "Build and deployment," set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`. Save.
4. **Wait ~1 minute**, then refresh — GitHub shows your live URL at the top of the Pages settings screen.

If you named the repo `<username>.github.io`, your site is live at `https://<username>.github.io`. Otherwise it's `https://<username>.github.io/<repo-name>`.

## Before you publish

- **Add your LinkedIn URL.** Open `index.html`, find `id="linkedin-link"` near the bottom, and replace the `href="#"` with your actual profile link.
- **Phone number left out on purpose.** Your CV includes a phone number, but I kept it off the public page — email is usually enough for a portfolio, and it avoids putting your number somewhere search engines can index it. Add it back in the footer if you'd rather have it there.
- **Résumé download (optional).** If you want a "Download résumé" button, export your CV to PDF, name it `resume.pdf`, upload it alongside `index.html`, and I can add the button and link for you.

## Making changes later

Every section is a labelled `<section id="...">` block in `index.html` — profile, casework, research, skills, education, certifications, contact. Edit the text directly, commit, and Pages redeploys automatically within a minute or two.
