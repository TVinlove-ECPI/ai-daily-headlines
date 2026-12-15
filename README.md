# AI Daily Headlines Feed

A small, self-updating feed of daily AI news headlines, built for embedding
in an Articulate Rise course. No AI model, no API key. It pulls AI-related
headlines directly from the public RSS feeds of eight major outlets: The
New York Times, The Washington Post, NPR, TechCrunch, Wired, The Verge,
CNBC, and Axios.

This is keyword filtering across public feeds, not AI synthesis. It
collects and sorts real headlines; it doesn't summarize or interpret them.

## How it works

1. **`.github/workflows/daily-headlines.yml`** runs twice a day on a
   schedule (GitHub Actions), and can also be triggered manually from the
   Actions tab.
2. It runs **`scripts/fetch-headlines.js`**, which fetches all eight
   outlets' feeds. Because none of the feeds are AI-specific, each item is
   kept only if its title mentions an AI-related term. The script then
   sorts everything by date and writes the combined list to
   **`docs/headlines.json`**.
3. **GitHub Pages** serves that file publicly from
   `https://<username>.github.io/<repo>/headlines.json`.
4. The Rise course embeds a small HTML/JS block that fetches that URL
   and renders it as a formatted, dated, source-labeled headline list
   for learners. See `rise-headlines-embed-github.html`.

Nothing in this repo needs a secret, API key, or manual daily update.
Once set up, it runs itself.

### Why Reuters and AP aren't included

Neither outlet publishes a public RSS feed anymore. An earlier version of
this script routed around that using Google News' public search feed, but
Google intermittently blocks direct access to those redirect links
(`ERR_BLOCKED_BY_RESPONSE`), so links would sometimes fail for learners.
Rather than ship unreliable links, those two sources were dropped. NPR's
feed has also been known to occasionally block non-US traffic; the script
skips any source that fails rather than breaking the whole feed, so this
only means NPR's headlines are sometimes thinner on a given day, not that
anything is broken.

## Repo structure

```
.github/workflows/daily-headlines.yml   # the schedule (runs twice a day)
scripts/fetch-headlines.js              # fetches, filters, and combines all 8 feeds
docs/headlines.json                     # generated output (served via Pages)
```

## Changing how many headlines show

The number of items displayed in Rise is set separately from how many are
collected. In `rise-headlines-embed-github.html`, find:

```
var ISSUES_TO_SHOW = 5;
```

Change the number and re-paste the file into Rise's embed block. (The
underlying `headlines.json` holds up to 30 items regardless, so changing
this number only affects what's displayed, not what's collected.)

## Changing the schedule

Edit the `cron` lines in `daily-headlines.yml`. It's currently set to run
at `0 11 * * *` and `0 19 * * *` (11:00 and 19:00 UTC), which is about
4:00 a.m. and noon in Denver in winter. Cron times are in UTC and don't
shift with daylight saving, so adjust the hours if you want headlines
ready earlier or later for your timezone.

GitHub doesn't guarantee scheduled runs fire at the exact time; they can
start several minutes to over an hour late during busy periods. If the
feed looks a day behind, check the Actions tab and use **Run workflow** to
trigger an update manually.

## If it stops working

- **Actions tab** shows the history of every run. A red X means it
  failed; click in to see the error log.
- Click into a run and expand the "Fetch headlines" step. It logs how
  many items came from each of the 8 sources, and warns (without failing
  the whole run) about any source that didn't respond.
- If one or two sources go quiet for good (an outlet changes its feed
  URL or format), edit the `SOURCES` list near the top of
  `fetch-headlines.js`. Each entry is just a name and a URL, easy to
  update, remove, or add to.
- The Rise embed shows a friendly fallback message rather than breaking
  the page if `headlines.json` is ever unreachable.
- A "Node.js 20 is deprecated" warning on a run is informational only and
  doesn't affect the feed.

## Attribution

Headlines and links are sourced from the public feeds of The New York
Times, The Washington Post, NPR, TechCrunch, Wired, The Verge, CNBC, and
Axios. This repo only stores and displays their public titles and links.
No article content is reproduced.
