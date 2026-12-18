# Cloudflare Access setup

Keep Cloudflare Access on ONLY these paths (Zero Trust > Access > Applications, self-hosted, add each as a path):
- /collections.html
- /Georgia.html, /Galicia-Portugal.html, /Algeria.html, /London-Film-Photography.html, /album.html
- /Georgia/*, /Galicia/*, /Algeria/*, /London/*  (the photo folders)

Public (remove the site-wide application, or add a Bypass policy for): /, /index.html, /weddings.html, /wedding-shoot-*.html, /mainGallery/*, /gallery.js, /Weddings/*, /styles.css

Access policy: allow listed emails. When someone emails you, add their address to the policy.
Put photos meant to be public in /mainGallery or /Weddings, never in the protected folders.
