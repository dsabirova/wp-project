# Halden client form: dashboard first

A clickable prototype of the client form for Sarah Chen, CFP®, an advisor at Halden Wealth Partners (a fictional firm).

The client, Daniel Whitaker, sees a sample dashboard of what Sarah needs. He uploads his documents or answers step by step: about him, income, assets, debts and goals. Then he checks his own dashboard and sends it to Sarah. He can also delegate the form to his assistant or connect Claude.

## Open it

Static HTML, no build step and no dependencies. Open `index.html` in a browser, or put the folder on any static host.

## Put it on GitHub Pages

1. Create a repository and upload every file from this folder to its root.
2. In the repository, open Settings, then Pages. Under Build and deployment, choose Deploy from a branch, then `main` and `/ (root)`.
3. After a minute the prototype opens at `https://<your-username>.github.io/<repository>/`.

## What's inside

- `index.html`: the start page.
- `LiteD*.dc.html`: the pages of the flow.
- `sarah.jpg`: the advisor's photo.
- `vercel.json`: tells search engines not to index the site when it runs on Vercel.

Every page also carries a `noindex` tag, so the prototype stays out of search results wherever it is hosted.

Answers stay in the browser while you click through. Opening the start page in a new tab clears them.
