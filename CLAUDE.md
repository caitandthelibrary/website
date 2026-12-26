# caitandthelibrary link page

A one-page "link in bio" site (https://caitandthelibrary.com) for the bookish Instagram account @caitandthelibrary, used instead of Linktree. Most visitors arrive from Instagram on a phone.

## Structure

Plain HTML and CSS. There is no build step, framework, package manager or test suite; keep it that way unless asked. The only JavaScript fills in the library card.

- `public/index.html`: the whole page
- `public/style.css`: all styles
- `public/current-book.js`: the title and author on the library card. Cait edits this by hand on GitHub from a phone, so keep it to two simple lines and keep the steps in its comments accurate
- `public/fonts/`: self-hosted Shrikhand (display) and Atkinson Hyperlegible (text), with their licenses
- `public/icons/`: link logos. StoryGraph, Threads, Bluesky and Instagram are real logos from Simple Icons; books, bag and gift are our own drawings for sites without one there
- `public/avatar.jpg`: the 400px profile photo shown on the page
- `public/favicon.svg`, `favicon.ico`, `apple-touch-icon.png`: the book-stack icon; update all three together, and raise the `?v=` number on their links in `index.html` so browsers fetch the new ones
- `public/preview.jpg`: 1200x630 link preview card; it includes the photo, handle and tagline, so remake it if those change. `og:image` must use the full site address
- `originals/PFP.JPG`: the full-size original photo (1.4 MB), kept out of the published site
- `wrangler.jsonc`: Cloudflare config, which serves `./public` as static assets

Everything in `public/` is publicly accessible once deployed. Keep notes, drafts and original files out of it.

## Preview and deploy

- Preview: open `public/index.html` in a browser, or run `npx wrangler dev`. Check it at phone width.
- Pushing to `main` updates the live site within a couple of minutes, so ask before committing or pushing.

## Content conventions

- Visible text is lowercase, casual and friendly. Discount codes keep their capitals.
- Each link is one `<a>` line inside a `.stack` in `<nav>`, grouped by `.shelf` under an `<h2>` label. The Pango code is a `.coupon` and email is an `.envelope`.
- The `.card` library card at the top features one book Cait is currently reading, with a link to the full StoryGraph list. Both StoryGraph pages are public only while Cait's profile is set to public. Never publish placeholder text or guess a title.
- Section order: reading, then shop/discounts/wishlist, then socials (Instagram last, since visitors come from there), then contact.
- Every link that earns money carries the same `<small class="tag">earns commission</small>` sticker. The `.note` explaining it stays above those links. Currently tagged: the Soolla affiliate link and the Pango discount code.
- The copyright year is in the `<footer>`.
- Don't alter the `sca_ref` value in the Soolla URL or the Pango code; they are how commission is tracked.
- Profile URL formats: Bluesky needs the full handle (`caitandthelibrary.bsky.social`), and Threads needs the `@`.

## Analytics

Cloudflare adds its Web Analytics script to the live page automatically, so don't add a snippet to the HTML. It counts visits, not clicks on individual links.

## Style and accessibility

- The page is a painted bookcase: the photo sits on the top shelf, links are books in stacks, and each new element should be something you'd find in a library. Books are coloured by `nth-child`, so new links need no extra classes. Colours and fonts are variables at the top of `style.css`.
- Animations are CSS only, stay inside the `prefers-reduced-motion: no-preference` block, and stop within five seconds. Nothing loops forever.
- Don't load fonts or anything else from other sites.
- Decorative drawings are inline SVG with `aria-hidden="true"`.

- Keep the short plain-English comments in the HTML, CSS and config; they make the files easy to edit by hand.
- Keep the `:focus-visible` outline, real headings, descriptive alt text and readable colour contrast.
- Resize images to roughly 2-4x their display size before adding them.

## License

The Apache license covers the code only, not Cait's photos, writing or artwork. `README.md` states the split; update it when adding other people's fonts, logos or images.
