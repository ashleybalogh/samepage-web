# samepage-web

The public web pages for Well Read Friends (working name
SamePage), served by GitHub Pages. The app itself
lives in a private repository.

- `index.html` — the front page. It contacts nobody else: the covers are drawn
  in the page and the fonts are in `fonts/`. It carries a `noindex` line that
  keeps it out of search engines until the site is announced.
- `fonts/` — Source Serif 4 (trimmed to Latin letters) and Source Sans 3
  (whole, because its licence reserves the name for unmodified copies), each
  with its licence.
- `invite/` — the invite landing page. A friend who taps an invite link lands
  here with no app and no account. The page asks the SamePage database for a
  preview of the inviter's side using the public anon key and shows one thing:
  who is asking, what they are reading, and how to get in.

Static files only. A push to `main` publishes.
