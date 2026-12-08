# Urgently, Eventually — COP31 in Cartoons

A responsive, static editorial website for ten hand-drawn COP31 cartoons and their captions. It uses the periwinkle and coral direction from `style_idea.png`, a distinct soft background tone for each cartoon, small picture-frame borders, and a sticky contents bar.

## Publish with GitHub Pages

1. Sign in to GitHub and create a **new repository**. Give it a name such as `cop-cartoon-site`. For a personal site at `yourname.github.io`, name the repository `yourname.github.io` instead.
2. On your computer, open this project folder. Upload the site files and artwork into the repository root. Keep `index.html`, `styles.css`, `script.js`, `antalya.gif`, `all_cartoons.jpeg`, and all `Cartoon` image files together at the top level. You can leave the original caption document and design reference images out if you prefer.
3. On GitHub, open the repository and choose **Add file → Upload files**. Drag in the files, wait for the upload to finish, enter a commit message such as `Add COP cartoons website`, then click **Commit changes**.
4. Open **Settings → Pages** in the repository. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and `/(root)` folder, then click **Save**.
5. Wait a minute or two, then refresh the Pages settings. Follow the published site link shown there.

If you make changes later, upload or edit the changed files and commit them to `main`; GitHub Pages will publish the update automatically. Keep the filenames unchanged unless you also update their references in `index.html`.

The site is plain HTML, CSS, and JavaScript. It has no build step. Keep the cartoon image files beside `index.html` so their relative image links continue to work. Google Fonts are used when available; the site falls back to installed serif and sans-serif fonts if a visitor is offline.

## Files

- `index.html` — page content and all ten caption texts
- `styles.css` — layout, typography, colors, responsive rules, and frame styling
- `script.js` — reading progress and active contents indicator
- `Cartoon1.jpeg` … `Cartoon10.jpeg` (Cartoon7 is PNG) — artwork used by the page
- `Cartoon_Captions.docx`, `style_idea.png`, and `Backround_idea_blockedcolors.png` — original reference materials; the site does not need them to run
