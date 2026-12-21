# Stack proposal

Recommendation: Hugo, with Markdown and YAML front matter in git. No client-side framework. Nothing is built yet.

## Why Hugo

- It ships as a [single executable](https://gohugo.io/about/features/). There is no package tree to keep patched, so a sweep two years from now has one version number to pin.
- It reads [local YAML data files](https://gohugo.io/about/features/), so the sources registry can feed the pages and a public sources page.
- Its [render hooks](https://gohugo.io/about/features/) control how every link is output. That gives us one place to catch affiliate or tracking links at build time.
- The latest stable release listed on [Wikipedia](https://en.wikipedia.org/wiki/Hugo_(software)) is 0.163.1, June 2026, Apache 2.0 license. Pin the current version when we build.

The cost is Hugo's template language, which is harder to read than plain HTML, in my judgment. A site this simple needs few templates.

## Why not Eleventy

It would do the job. But it is mid-change: it was [renamed Build Awesome in March 2026](https://www.11ty.dev/blog/feed.xml), its version 4 was still in alpha when last mentioned there, and it was raising money for a paid product on Kickstarter. It is also distributed through npm, which means more dependencies to watch.

## Season tabs

The four seasons need no framework. Each trip builds as plain pages, one address a season, with a color theme for each.

## Left for later

Hosting, domain, and theme. None affects the outline or the mock.

If Hugo ever stops suiting us, the pages are still plain Markdown and move with little work.
