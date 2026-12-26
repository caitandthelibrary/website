# caitandthelibrary link page

A one-page "link in bio" site (https://caitandthelibrary.com) for the bookish Instagram account @caitandthelibrary, used instead of Linktree. Most visitors arrive from Instagram on a phone.

## Structure

Plain HTML and CSS. There is no build step, framework, JavaScript, package manager or test suite; keep it that way unless asked.

- `public/index.html`: the whole page
- `public/style.css`: all styles
- `public/avatar.jpg`: the 400px profile photo shown on the page
- `public/favicon.svg`, `favicon.ico`, `apple-touch-icon.png`: the book-stack icon; update all three together
- `public/preview.jpg`: 1200x630 link preview card; it includes the photo, handle and tagline, so remake it if those change. `og:image` must use the full site address
- `public/PFP.JPG`: the full-size original (1.4 MB); don't use it on the page
- `wrangler.jsonc`: Cloudflare config, which serves `./public` as static assets

Everything in `public/` is publicly accessible once deployed. Keep notes, drafts and original files out of it.

## Preview and deploy

- Preview: open `public/index.html` in a browser, or run `npx wrangler dev`. Check it at phone width.
- Pushing to `main` may update the live site, so ask before committing or pushing.

## Content conventions

- Visible text is lowercase, casual and friendly. Discount codes keep their capitals.
- Each link is one `<a>` line inside `<nav>`, grouped under an `<h2>` section label.
- Section order: reading, then shop/discounts/wishlist, then socials (Instagram last, since visitors come from there), then contact.
- Label every link that earns money on its button, and keep the `.note` disclosure in step with those links. Currently:
  - Soolla: affiliate link, labelled "(affiliate)"
  - Pango discount code: labelled "(earns commission)"
- Don't alter the `sca_ref` value in the Soolla URL or the Pango code; they are how commission is tracked.
- Profile URL formats: Bluesky needs the full handle (`caitandthelibrary.bsky.social`), and Threads needs the `@`.

## Style and accessibility

- Keep the short plain-English comments in the HTML, CSS and config; they make the files easy to edit by hand.
- Keep the `:focus-visible` outline, real headings, descriptive alt text and readable colour contrast.
- Resize images to roughly 2-4x their display size before adding them.
