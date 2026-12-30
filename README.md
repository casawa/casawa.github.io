# Personal website

Plain files. GitHub Pages builds them (with Jekyll) every time the `master` branch changes.

Site updates are committed straight to `master`, with no pull request.

## Add a post
Create a file in `_posts/` named `YYYY-MM-DD-short-title.md`:

    ---
    title: The title of the post
    summary: One line on what it argues.
    ---
    Write the post here in plain text (Markdown).

It appears under "Writing and talks", newest first. The home page shows only the year. To show a looser date such as "Summer 2025" on the post itself, add `date_label: Summer 2025` under the title. A file dated in the future stays hidden until that date and the next rebuild.

## Change other things
- Words on the home page: `index.html`
- Talks: `_data/talks.yml`
- Photo: `assets/chai.jpg`
- Colors and type: `assets/style.css`

## Use your own domain later
1. Buy the domain.
2. In the repository: Settings, then Pages, then Custom domain.
3. Add the DNS records GitHub shows at your domain registrar.
4. Change `url` in `_config.yml`.
