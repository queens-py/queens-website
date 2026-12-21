## Installation

### Installing Ruby & Jekyll
 
If this is your first time using Jekyll, please follow the [Jekyll docs](https://jekyllrb.com/docs/installation/) and make sure your local environment (including Ruby) is setup correctly.
Ruby can be installed with Ruby Version Manager: [instructions for ubuntu](https://github.com/rvm/ubuntu_rvm).
Ask an admin to execute `sudo usermod -a -G rvm $USER` for you. In order for the group change to take effect you have logout/in from your PC. (Sketchy alternative: ssh to your own PC and continue the process.)

Use ruby version 2.7.5 because newer versions cause a LoadError. A specific version can be installed using:
```
rvm install 2.7.5
```

### Installing Theme

Clone the `git` repo.

To run the theme locally, navigate to the theme directory and run:

```
(sudo) bundle install
``` 

To start the Jekyll local development server.

```
bundle exec jekyll serve
``` 

To build the theme.
 
```
bundle exec jekyll build
```

The current theme is based on the [Jekyll Serif](https://github.com/zerostaticthemes/jekyll-serif-theme)

## Viewing a website built by GitHub Actions

Each run of the `build` workflow uploads the website as the artifact `queens-website`.
Pull requests from branches of this repository are also previewed automatically at `https://www.queens-py.org/_preview/<PR-number>/`, so downloading the artifact is rarely needed.

If you would still like to inspect the website via the downloaded artifact, unzipping and opening the website will show it without styling: its links start at the site root (e.g. `/assets/css/style.css`, or `/_preview/<PR number>/assets/...` in pull request builds), which a browser resolves against the root of your file system.
For the correct styling, serve the website locally instead:

```
mkdir -p site/_preview/<PR-number>
unzip queens-website.zip -d site/_preview/<PR-number>
python3 -m http.server -d site
```

Then open `http://localhost:8000/_preview/<PR-number>/` in your browser.
For a build of `main`, unzip into `site` directly and open http://localhost:8000/.
