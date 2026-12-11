# smallsteps
![Small Steps](smallsteps%20banner.jpg)
An open collection of practical tools, templates and notes for people working in sustainability. Mostly for small teams, and for anyone handling it alongside another job.

Source for [smallsteps.here](https://smallsteps.here) — a small collection of sustainability tools and notes.

Static HTML. No build step, no framework. The folder is dragged into Cloudflare Pages as-is.

## What the site is

An open collection of practical tools, templates and notes for people working in sustainability, mostly in small teams or handling it alongside another job. Free to read. No paywall, no schedule, no obligation to grow.

Full reasoning is on the live site: [smallsteps.here](https://smallsteps.here).

## Files

```
index.html          Home page and contact form
privacy.html        What the contact form collects
tools.html          The collection listing
404.html            Error page
robots.txt
llms.txt
LICENSE.txt         MIT — covers the HTML source
LICENSE-CC-BY.txt   CC BY 4.0 — covers the written text
```

## Deploying

Cloudflare Pages, direct upload. Drag the folder itself — the files must sit at the top level, not inside a `smallsteps/` subfolder.

```
curl -sI https://smallsteps.here | head -3
```

`200` with `content-type: text/html` means it deployed.

## Not in this repo

The contact form posts to a Cloudflare Worker at `form.smallsteps.here`, which lives in the Cloudflare dashboard. It holds the Resend API key, the Turnstile secret, and the `CONTACT_TO` address. None of that is here, and none of it should ever be committed.

If the form breaks, check the Worker log in the Cloudflare dashboard before reading this code.

## Tools

A tool hosted at `smallsteps.here/tools/name` has its source here, under `tools/`.

A tool that lives as its own GitHub project is linked from `tools.html` and its source sits in a separate repo, not this one.

## Licence

Code: MIT, see `LICENSE.txt`.
Text: CC BY 4.0, see `LICENSE-CC-BY.txt`.

Third-party projects linked from `tools.html` keep their own licences, listed beside each entry.
