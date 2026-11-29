# ndigocartel.com

Static site on GitHub Pages (repo rza-boop/ndigo-site). www.ndigocartel.com is the main address and the bare domain redirects to it. DNS is at Namecheap: the apex has the four GitHub Pages A records and www is a CNAME to rza-boop.github.io. Every setHosts call must pass `EmailType=FWD` (Namecheap email forwarding), and the records from before go-live are in `_build/namecheap-before.xml`.

- Pages: `/` home (TV wall), `/books/`, `/playlists/`, `/games/`, `/merch/`. Each one is the approved review comp with its review bar hidden.
- To rebuild after changing a comp: put the comp HTML in `_build/src/` (home.html, books.html, playlists.html, games.html, merch.html), run `python3 _build/build_site.py _build/src`, copy index.html to 404.html, then commit and push.
- The games sign-up posts to our isolated Kit v4 capture proxy (`https://ndigo-subscribe.pages.dev/api/subscribe`, source in `CreatorLand/ops/kit/subscribe-worker/`), tagging subscribers with `ndigo-games`, `the-tester`, `the-tester-site`, and `early-player`.
- The merch checkout is disabled ("booth opens soon") until the ndigo cartel Fourthwall shop exists.
- Legal entity (Rza, 13 Nov 2026): the company is Dream Bigger Media Group, LLC; ndigo cartel is the brand and the site. The build adds "a division of Dream Bigger Media Group, LLC" to the home footer and writes `/privacy/` (text and contact address are in `_build/build_site.py`, `build_privacy`). 404.html keeps its own title: do not overwrite it with index.html without restoring "not found · ndigo cartel".
