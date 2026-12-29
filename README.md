# Xinbo Zhang’s academic homepage

Built with [AcademicPages](https://github.com/academicpages/academicpages.github.io). The theme attribution and license are included.

## Local preview

Use Ruby 3.3. From the project directory run `bundle install` followed by `bundle exec jekyll serve`. Open the local URL printed by Jekyll.

## Editing

- Edit `_pages/about.md` for the home page and `_config.yml` for the sidebar. To add a portrait, put the image in `images/` and update `author.avatar`.
- Add journal articles and conference papers to `_publications/`. Copy an existing entry of the same type to keep the author, year, venue, and link fields consistent.
- Edit `_data/research_outputs.yml` for working papers, submitted manuscripts, and conference presentations.
- Edit `_data/people.yml` to update academic profile links. Each spelling used in a byline maps to the scholar’s profile.
- Edit `_pages/service.md` for teaching, conference service and peer review.
- The original CV PDF is retained in the source folder and excluded from the generated site.

## GitHub Pages

Create a repository named `USERNAME.github.io`, using your GitHub username. Put the contents of this project at its root, including the hidden `.github/workflows/pages.yml`. Under **Settings → Pages → Build and deployment**, choose **GitHub Actions**. Push to the default branch (main or master), or run **Publish academic homepage** from the Actions tab. The workflow builds the site and uses the domain and base path reported by GitHub Pages.
