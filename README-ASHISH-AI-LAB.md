# Ashish AI Lab — GitHub Pages

A branded static learning page embedding the LLM visualization by Brendan Bycroft.

## Deployment
The repository includes a GitHub Actions workflow at `.github/workflows/deploy-pages.yml`. In GitHub, open **Settings → Pages → Build and deployment → Source**, choose **GitHub Actions**, then save. The workflow deploys the `site/` directory on pushes to `main`.

Expected URL:
https://ashishgc.github.io/Full-Roadmap-with-LLM-Visualization_RAG-Simulator_etc/

## Embedding and attribution
The page embeds https://bbycroft.net/llm in an iframe and links to the original. Brendan Bycroft is credited in the page. Embedding is subject to the origin site's framing policy (for example, X-Frame-Options and Content-Security-Policy frame-ancestors). If the browser reports that framing is refused, do not try to bypass that restriction; use the direct source link or obtain permission / an approved embed or redistribution arrangement.

This is an independent wrapper, not affiliated with or endorsed by the original creator. No original visualization source code or assets are copied into this repository.
