# SECRET.AI — Before & After AI Showcase

Luxury black & gold portfolio for AI image transformations: interactive Before/After slider, copy-able AI prompts, WhatsApp/Instagram links, an assistant chatbot and an admin panel.

This is a pure static site (HTML + CSS + JS). No PHP or database needed.

## Publish on GitHub Pages
1. Create a GitHub repository and push these files.
2. **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`**.
3. Your site appears at `https://<username>.github.io/<repo>/`.

## Admin panel
Click **Admin** in the header/footer and sign in, then add/edit projects, replace Before/After images and edit prompts.

> **Note:** the login check runs in the browser and the hashed password is in `assets/js/static-admin.js`. It only hides the editor from casual visitors. Edits are saved in the editor's own browser (IndexedDB), so other visitors will not see them. To make changes public, edit `index.html` / `uploads/`.
> To change the password, set `PASS_HASH` in `assets/js/static-admin.js` to `sha256("secret.ai/" + yourPassword)`.

## Structure
```
index.html            the site
assets/               css, js, images
uploads/projects/     sample Before/After images
```
