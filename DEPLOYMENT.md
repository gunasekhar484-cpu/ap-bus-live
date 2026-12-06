# AP Bus Live public site

This optimized folder is ready for static hosting. The app is public and does not require sign-in from riders.

## Publish with Cloudflare Pages

1. Create or sign in to a Cloudflare account yourself; do not share passwords or API tokens in chat.
2. In the Cloudflare dashboard, go to **Workers & Pages** and choose **Create application > Get started > Drag and drop your files**.
3. Enter a project name and upload `AP-Bus-Live-public.zip` or the contents of this folder.
4. Select **Deploy site**. Cloudflare will provide a public address at `<project-name>.pages.dev`; riders can open it without accounts.
5. A custom domain can be attached later if you get one.

Cloudflare's [Direct Upload guide](https://developers.cloudflare.com/pages/get-started/direct-upload/) documents the upload steps and generated `pages.dev` address. Its [custom domain guide](https://developers.cloudflare.com/pages/configuration/custom-domains/) covers domain setup.

Keep the `data/` folder beside `index.html`; it has all 65 compressed statewide schedule files. Use HTTPS so location and installable-app features can work. Live locations use a public community feed and may be delayed or unavailable.

The standalone `../index.html` remains bundled for opening on one device. This optimized build omits that embedded copy to reduce the initial download.
