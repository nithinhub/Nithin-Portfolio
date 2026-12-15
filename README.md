# Nithin Sethu portfolio

Run `npm start`, then open http://localhost:3000. No npm dependencies are required. `npm run check` checks JavaScript syntax. `npm run build` regenerates index.html from build.py and the saved WordPress article response.

The provided Git workspace was empty. The public website is WordPress with Elementor and Rank Math; this implementation is a standalone HTML/CSS/JavaScript redesign, not an installed WordPress theme. Keep the current WordPress article routes, tools, feeds, schema integrations and sitemap_index.xml when integrating it into the live installation. Do not replace the WordPress installation with this folder wholesale. The local server redirects existing about, works and services paths to homepage sections; blog paths remain on the live site.

Content sources: the public homepage, /works/, and /wp-json/wp/v2/posts?per_page=3&_embed. Five showcase images were downloaded from the existing portfolio. They are existing presentation assets, not newly captured live-site screenshots. No client metrics or new testimonials were created. Fictora Labs and Zena AI were omitted because the inspected portfolio did not establish those project contributions.

Articles are a build-time snapshot of the existing WordPress API, with their original URLs. Refresh posts.json from that API and run the build to update them. When installing in WordPress, replace this snapshot with the native post loop.

The contact form validates required fields and prepares a WhatsApp message; the visitor must review and send it. It has no email delivery backend. The live site's email is listed as nithinsss750@gamil.com and needs confirmation before adding email links. No test message was sent.

Browser review covered desktop 1280px, mobile 390px and tablet 820px; navigation, mobile menu, form fields, image loading and console errors were checked. No horizontal overflow, broken loaded images or console errors were observed. Lighthouse/Core Web Vitals have not been measured. External client site availability and production deployment remain separate checks.
