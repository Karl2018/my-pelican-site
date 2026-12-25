Title: About
Slug: about

Hi, I'm Karl. This site began at a Python meetup in September 2024, where I had a go at building a website with [Pelican](https://getpelican.com/), a static site generator written in Python.

I got as far as a first article saying "Hello World", but the site never made it online. It sat unfinished on GitHub until December 2026, when I finally got it working.

## What was wrong

The site itself built fine. Getting it published was the problem:

- GitHub Pages wasn't switched on.
- The site address was blank in the settings, so the links and styling would have pointed to the wrong place.
- The workflow that was meant to publish it needed replacing.

## How it works now

I write posts in Markdown and push them to GitHub. GitHub Actions then runs Pelican and publishes the result to GitHub Pages.

The code is [on GitHub](https://github.com/Karl2018/my-pelican-site) if you'd like a look.
