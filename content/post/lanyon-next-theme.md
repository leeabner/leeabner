---
title: "Lanyon Next Theme"
date: 2026-11-18T13:30:00-06:00
draft: false
description: "How updating my blog's old theme turned into publishing my first Hugo theme"
categories: ["general"]
tags: ["hugo", "Github"]
---

When I started this blog back in 2018 I picked a [Hugo](https://gohugo.io) theme called Lanyon and never really thought about it again.  It is a port of a Jekyll theme by Mark Otto, and I liked it because it gets out of the way.  There is one column of text and a sidebar that slides out when you click the menu button.  Now that I am posting again, I started to wonder if my setup still matched the way Hugo does things today, and if the theme was even still supported.

It wasn't.  The Hugo version of Lanyon had not been updated since 2021.  What started as a quick check turned into updating the theme, pulling it out into its own project and submitting it to the Hugo themes site.  The new theme is called [Lanyon-Next](https://github.com/leeabner/lanyon-next).

Like my last post, I had a lot of help from [Claude](https://claude.ai) with this one.  It did most of the template work and I made the decisions along the way.

## What was out of date

The good news is that the site still built on the latest version of Hugo without any errors or warnings.  The bad news is that a lot of things were working more by luck than anything else.

- My config file was still called `config.toml`.  Hugo has used `hugo.toml` for a while now.
- The theme used an older template layout where every page includes a header file and a footer file.  Current Hugo uses a single base template that the other pages fill in.
- The CSS was three separate files served as is.  Hugo can now bundle and minify them into one file.
- The link to my RSS feed pointed to `/atom.xml`, which didn't exist.  Hugo creates `/index.xml`.  Anyone trying to subscribe from the page would have gotten a 404.
- There were no description or social sharing tags, so the `description` I had been putting at the top of my posts was never used for anything.

## Updating it in place

My first thought was to switch to a different theme, and [PaperMod](https://github.com/adityatelange/hugo-PaperMod) was the closest supported one.  In the end I decided I liked the look of Lanyon too much to give it up, so I decided to update it instead.  The theme is only a handful of template files, so it wasn't a huge job.

Everything went through a pull request so the Github Action from my last post could build it before anything was deployed.  The nice part is that the pages looked exactly the same after the changes.  We compared the content of every page before and after to make sure.

## Turning it into a real theme

Once it was updated, I wondered if anyone else might want to use it.  To do that, the theme couldn't have anything about my blog built into it.  My sidebar image, my Github link and the links in the sidebar were all written directly into the theme files.  Those all moved into my blog's config file, so anyone using the theme can set their own.

From there the theme moved into its own repository on Github with a README, an example site and new screenshots.  The original theme was MIT licensed, which means I can build on it as long as I keep the original copyright notices, so both Mark Otto and the author of the Hugo version are credited.  My blog now pulls the theme in as a git submodule, the same way it did before, except now it is pointing at my theme instead of the old one.

## Dark mode

The one new feature I added is dark mode.  If your computer or phone is set to dark mode, the blog will switch to dark colors on its own.  It doesn't need any JavaScript, the browser just loads an extra stylesheet when it sees you prefer dark.  Anyone using the theme can also force it to always be light or always be dark.

## Things I learned along the way

**Browsers really hang on to favicons.**  I updated my favicon a few days ago and couldn't figure out why I was still seeing the old one.  The new one was on the site, but Safari keeps its own cache of icons and doesn't check for new ones very often.  The fix for visitors was to add a version number to the end of the icon's address that changes whenever the file does.  For me, I still had to quit Safari and clear its icon cache by hand.

**Tags need to be spelled the same.**  I had one post tagged `aws` and another tagged `AWS`.  Hugo treats them as the same tag but picks one of the spellings to display, and it doesn't always pick the same one.  Depending on the build, the tag showed up as AWS or Aws.

**Submitting a theme has rules.**  The Hugo themes site wants screenshots at specific sizes, a file saying which versions of Hugo the theme supports, and full web addresses for any images in the README.  Since Lanyon is already on the list, I also had to explain why mine is different enough to be listed separately.

## Wrapping up

The theme is submitted to the [Hugo themes site](https://themes.gohugo.io) and is waiting for one of the maintainers to review it.  Whether it gets listed or not, the blog is on a theme that is current again, and I learned a lot more about how Hugo themes work than I expected to.  I also ended up with my first open source project, which I never really planned on.  If you try out [Lanyon-Next](https://github.com/leeabner/lanyon-next) and find something that doesn't work, feel free to open an issue.
