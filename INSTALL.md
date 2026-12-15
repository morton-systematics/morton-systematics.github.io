<!-- Built by Claude (Claude Code, claude-opus-5-5) in an interactive session with Andrew Hipp, 2026-12-14. -->
# Working on the website

This site is written in Markdown and turned into web pages by [Jekyll](https://jekyllrb.com/). GitHub builds and publishes it automatically every time you push to `main`. You can also preview it on your own computer before pushing.

- Live site: https://morton-systematics.github.io
- Repository: https://github.com/morton-systematics/morton-systematics.github.io

## 1. One-time GitHub setup

1. On GitHub, open the repository → **Settings** → **Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.

That's all. The workflow in `.github/workflows/pages.yml` does the rest.

## 2. Previewing locally (Windows)

### Install Ruby (once)

1. Download **Ruby+Devkit** (the recommended x64 version, 3.3 or newer) from https://rubyinstaller.org/downloads/ and run it with the default options.
2. At the end, leave **"Run 'ridk install'"** checked. In the window that opens, press **Enter** to accept the default (MSYS2 and the development toolchain), then press **Enter** again when it finishes.
3. Open a **new** terminal and check:

   ```
   ruby -v
   gem -v
   ```

### Install the site's packages (once, and after any change to `Gemfile`)

In the repository folder:

```
gem install bundler
bundle install
```

### Preview

```
bundle exec jekyll serve --livereload
```

Open http://localhost:4000. Pages rebuild and the browser refreshes when you save a file. Changes to `_config.yml` need a restart: press **Ctrl+C** and run the command again.

If `bundle install` fails on Windows, run `ridk install` again, choose option **3** (MSYS2 and MINGW development toolchain), and retry.

On macOS, install Ruby with Homebrew (`brew install ruby`) and follow the same steps from "Install the site's packages".

## 3. Publishing

Commit your changes and push to `main`:

```
git add -A
git commit -m "Describe your change"
git push
```

GitHub rebuilds the site in about a minute. Watch progress on the repository's **Actions** tab. A green check means it's live; a red X means the build failed, and clicking it shows the error (usually a typo in the front matter at the top of a page).

You can also edit files directly on github.com (pencil icon) and commit there. That triggers the same rebuild.

## 4. Editing content

See **[README.md](README.md)** for how to edit pages, post news, add people and publications, and the lab's house rules.
