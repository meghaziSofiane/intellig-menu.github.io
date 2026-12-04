# Animated TV Menu Boards — Portfolio

Static website: no build step, no server code. Open `index.html` to see the showcase.

## Structure

- `index.html`: the showcase page (6 shops, each with its counter scene and its 4 TVs)
- `tv/`: the 24 TV menus, each one a full-screen page (1920×1080, scales to any screen)
- `scenes/`: the 6 shop counters with 4 TVs each
- `assets/`: the food photos

## Host it on GitHub Pages

1. Create a new repository on GitHub, for example `menu-portfolio`.
2. Upload everything in this folder to the root of the repository (drag and drop works on the GitHub website).
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and the `/ (root)` folder, then **Save**.
5. After a minute or two, your site is live at `https://<your-username>.github.io/menu-portfolio/`.

## Edit before publishing

Search the files for `[YOUR STUDIO]`, `[phone / WhatsApp]`, `[email]` and `[@instagram]` and replace them with your details (they are all in `index.html`).

## Show a menu on a TV

Open any page in `tv/` in a browser on the TV or media player and press F11 (full screen). The design scales to the screen size automatically.
