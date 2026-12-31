# ju2tin.com

Source for https://ju2tin.com. [Hugo](https://gohugo.io) builds the pages from `src/` into the repository root, which Cloudflare Pages serves as is. Do not edit the built HTML by hand.

## Write a post

1. Add `src/content/blog/<slug>.md`. The page will be at `/blog/<slug>/`.

   ```markdown
   ---
   title: Title of the post
   date: 2026-12-26
   description: One or two sentences, shown on the blog page and in link previews.
   tags: [bazel, go]
   ---

   The post, in Markdown.
   ```

   Put images in `assets/v1/images/` and link them as `/assets/v1/images/<file>`.

2. Build, then open http://localhost:8000 to check it.

   ```sh
   go run github.com/gohugoio/hugo@v0.173.1 -s src
   python3 -m http.server
   ```

   Hugo skips posts dated in the future.

3. Commit the Markdown and the built files together.

When you change a published post, set `lastmod` in the front matter to the new date.

Add `draft: true` to the front matter to keep a post out of the build. Its Markdown is still public in this repository.

Hugo does not delete old output. After removing or renaming a post, delete `blog/` and build again.

## Change the home page

- Projects: `src/data/projects.yaml`
- Upstream commits: `src/data/commits.yaml`
- GitHub and LinkedIn addresses: `src/hugo.toml`
- Browser titles and page descriptions: `_index.md` in `src/content/` and `src/content/blog/`
- Everything else: `src/layouts/home.html`

## Design

The site is one tmux session with its output already printed. Keep to these rules when adding to it:

- Everything sits on a character grid. Widths are counted in `ch` and gaps in 1.5rem lines.
- Text has one size. Page titles are the only exception, at the terminal's double height.
- Color carries the meaning it has in a shell: yellow for commit hashes, green for the active pane, blue for links.
- Every prompt shows a command that could print the output below it.
- No JavaScript. `_headers` blocks it.

The font is Go Mono, under the license in `assets/v1/fonts/LICENSE.txt`.
