# Nazmus Sakib — portfolio website

Plain HTML, CSS and JavaScript. No build step.

All page content lives in **data.json**. You can edit it in two ways:
- **Owner login (recommended):** open `https://YOUR-SITE/admin/`, sign in with sakib.ku16@gmail.com, edit, and press Publish.
- **By hand:** edit data.json in GitHub and commit.

## One-time setup (Netlify + GitHub, free)
1. Create a GitHub account and a new repository (e.g. `portfolio`). Upload every file and folder from this zip, including `admin/` and `assets/`.
2. On netlify.com: **Add new site → Import an existing project → GitHub**, then pick the repository. Leave the build command empty, set the publish directory to `/`, and deploy.
3. In the Netlify site: **Project configuration → Identity → Enable Identity**.
4. Under Identity → **Registration**, choose **Invite only**. This stops anyone else from signing up.
5. Under Identity → **Services → Git Gateway**, click **Enable Git Gateway**.
6. Go to the **Identity** tab, click **Invite users**, and enter `sakib.ku16@gmail.com`.
7. Open the invitation email and click the link. It brings you to your site's editor, where you set your password.
8. From now on, sign in at `https://YOUR-SITE/admin/`. There's also an "Owner login" link in the footer.

Each time you press **Publish** in the editor, the change is saved to GitHub and Netlify updates the site in about a minute.

## Courses and course materials
In the owner editor, open **Website content → Courses taught**. For each course you can set:
- Course title and a short description
- Course content: add one topic per item; they show as a numbered list
- Course materials: give a title, pick a type (slides, notes, assignment, lab sheet…), then either **upload a file** (PDF, PPTX, DOCX) or paste a **link** (Google Drive, YouTube)

Uploaded files are stored in `assets/courses/` and students can download them from the course on the website. Keep each file under about 20 MB; for larger files, use a Google Drive link.

## Your address
The site is set up for https://nsakibku.github.io/ (GitHub Pages). If you move it to another address, change it in index.html (canonical, og:url, og:image), admin/config.yml (site_url), robots.txt, sitemap.xml and data.json (site.url).

## Notes
- Photos and certificates you upload in the editor go into `assets/`.
- Icon names come from lucide.dev. The icons the site uses are bundled in icons.js; any unknown name shows a link icon.
- To preview on your computer: **extract (unzip) the whole folder first**, then double-click index.html. Opening it from inside the zip will not show images.
- `data-offline.js` is only a copy of data.json for that offline preview. Edit data.json (or use the owner login); never edit data-offline.js by hand.
- The contact form opens the visitor's email app; it does not send mail by itself.
