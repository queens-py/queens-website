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

The current theme is based on the [Jekyell Serif](https://github.com/zerostaticthemes/jekyll-serif-theme)
