## Turin Website

This repository contains many of the components used to deploy the website onto Cloudflare Pages, Github Pages
and likely other providers in the future. You can freely access the website at turinflow.com.br, given it is
deployed and available.

**Our Objective**: Coordinate and take care of your schedules. We take care and keep an eye on traffic so you can make it. Just so you do your best, everyday.

_Note:_ This repository relies on assets hosted by _turinflow.com.br_ or _www.turinflow.com.br_. Fonts are and licensed for commercial use by Google Fonts _(fonts.google.com)_. Please utilize Google's CDN or any other provider instead of the endpoint hosted by Turin Flow. 

We are currently utilizing three fonts: Noto Sans, Google Flex Sans and Space Mono. 

_Note 2:_ This website is **NOT LICENSED** as an open source project. It _technically_ is open source, but we do not grant any individual user or company to copy or self-host our website(s) for any reason. We may take action against illicit activity.

### Status page

`/status` uses the site header and footer. It checks both services directly from the browser when opened and once per minute while the tab is visible. The page gives a plain-language answer and a local check time; endpoint results are available under “Detalhes técnicos”: 

- `https://g.turinflow.com.br/health` must return HTTP 200 with a JSON `message` of `200 OK`.
- `https://g.turinflow.com.br/lb` must return HTTP 200 with the plain-text body `200 OK`.

If the browser cannot confirm the result, the page offers “Verificar de novo” rather than reporting an outage.
