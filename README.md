# Personal website

A small Jekyll site for GitHub Pages.

## Publish
1. Create a repo named `yourusername.github.io` and push these files to the `main` branch.
2. In the repo, go to Settings > Pages and set the source to "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Visit https://yourusername.github.io after a minute or two.

## Edit
- `_config.yml`: name, tagline, email, photo, social links, nav
- `index.md`: About text
- `_data/news.yml`: News list (newest first)
- `_data/publications.yml`: Publications
- `_data/projects.yml`: Projects
- `research.md`, `cv.md`: page text
- `_posts/`: blog posts, named `YYYY-MM-DD-title.md`
- `assets/img/`: replace `profile.svg` with your photo and update `author.photo`
- `assets/pdf/cv.pdf`: your CV

## Preview locally (optional)
Install Ruby, then:
    gem install bundler jekyll
    jekyll serve
and open http://localhost:4000
