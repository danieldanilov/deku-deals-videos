# Deku Deals videos

A Tampermonkey userscript that puts YouTube reviews and gameplay right on [Deku Deals](https://www.dekudeals.com) game pages.

Deku Deals' wishlist emails are great for catching a sale, but every time I opened a game's page I still had no idea what the game was actually like, and trailers don't help much with that. So this adds three real videos to the page, right above the price history: a review, some gameplay, and the Switch version when there is one. You press play and watch them there, without leaving the page.

## What you get

- **Review**, shown big on top: the best match for "<game> review".
- **Gameplay**: real play, preferring the first hour over 20-hour full walkthroughs.
- **On Switch** (or **On Switch 2**): a video about the Switch version. When nobody has covered one, or the game isn't on Switch, that slot gets the next best review or gameplay video instead.

Trailers, teasers, "official" promo videos, Shorts and live streams are filtered out, and so are videos about other games in the same series ("Hades II" matches "Hades 2", but not the first Hades).

## Install

1. Install [Tampermonkey](https://www.tampermonkey.net/). In Chrome, Edge and other Chromium browsers, also switch on **Allow User Scripts** in Tampermonkey's extension details, or no script runs.
2. Open [deku-deals-videos.user.js](https://raw.githubusercontent.com/danieldanilov/deku-deals-videos/main/deku-deals-videos.user.js). Tampermonkey shows an install page; click **Install**.
3. [Get a free YouTube API key](#get-a-free-youtube-api-key), open any game page on Deku Deals, paste the key into the field in the **Videos** section and click **Save key**.

Tampermonkey checks this repo for new versions, so you get fixes automatically, and your key stays where you saved it. To change the key later, open the Tampermonkey menu on a Deku Deals page and pick **Set YouTube API key**.

## Get a free YouTube API key

The script asks YouTube's official Data API for the videos, which needs a key. It's free, and getting one takes your Google account and these steps in the [Google Cloud console](https://console.cloud.google.com/):

1. **Create a project.** Click the project picker at the top, then **New project**, give it any name (like "Deku Deals videos") and click **Create**.
2. **Turn on the YouTube API.** With that project selected, open the [API Library](https://console.cloud.google.com/apis/library), search for **YouTube Data API v3** and click **Enable**.
3. **Create the key.** Open the [Credentials page](https://console.cloud.google.com/apis/credentials), click **Create credentials**, then **API key**, and copy it.
4. **Restrict it.** On the key's page, under **API restrictions**, choose **Restrict key**, tick **YouTube Data API v3** and save. Leave **Application restrictions** on **None**: the requests come from Tampermonkey and Deku Deals pages, so a website restriction would block them.

You don't need to add a card or a billing account for this API.

## Is it free and safe?

It's free. Google gives every project a daily allowance of 100 searches, and you can see your usage on the [Quotas page](https://console.cloud.google.com/iam-admin/quotas). Each new game uses 3 searches (one per slot), and results are kept for 3 days, so going back to a game costs nothing. That works out to about 33 new games a day. The allowance resets at midnight Pacific time, and if you run out, the Videos section says so.

The key only runs public YouTube searches. Restricted as above, it can't do anything else, and it can't touch your Google or YouTube account. The worst a leaked key can do is use up your searches for the day. The script keeps it in Tampermonkey's storage for this script, not in the file, and sends it only to `www.googleapis.com`, in a request header rather than the URL. Videos play through YouTube's privacy-enhanced player (`youtube-nocookie.com`).

The script uses the API instead of reading YouTube's search pages because YouTube's terms don't allow scraping, and the API is the supported way to search.

## How it picks videos

1. It reads the game's name from the page and drops trademark signs and "Nintendo Switch 2 Edition".
2. It runs three searches, one per slot, for embeddable videos only, and looks up each video's length.
3. It throws out trailers and promo videos, anything under 2.5 minutes (Shorts and most trailers), live streams, titles mostly in another script, and videos that aren't about this game. A title has to contain the game's name, or most of its words.
4. Gameplay prefers videos under 3 hours and only falls back to longer ones when there's little else. The Switch slot needs the Switch version in the title (Mario's P-Switch doesn't count).
5. The same video never shows twice.

## Browsers

Built and tested in Chrome. It also works in the Search browser for macOS, which runs Chrome extensions on Apple's WebKit, with one difference: opening the install link there shows the code instead of Tampermonkey's install page, so install it through Tampermonkey's **Utilities** tab, **Import from URL**, with the link above.

## Settings

These are at the top of the script. Edits here are replaced by the next update, unless you set `@downloadURL` and `@updateURL` to `none` in the header, which stops the updates.

| Setting | Default | What it does |
|---|---|---|
| `MAX_EMBEDS` | `3` | How many videos to show. |
| `MIN_SECONDS` | `150` | Videos shorter than this are skipped (Shorts, most trailers). |
| `CACHE_MS` | 3 days | How long results for a game are kept before searching again. YouTube's API policy allows up to 30 days. |
| `JUNK` | trailers, teasers... | Words that rule a video out by its title. |

## Tests

The tests run the script's logic against made-up games and a fake YouTube API: which videos each slot keeps and drops, game name matching, every error YouTube can send back, how the key is sent, and a check that no real key ever ships in the file.

```bash
npm install
npm test
```

`npm test` lints with the same ESLint rules as Tampermonkey's editor, then runs the suite.

## License

MIT, see [LICENSE](LICENSE).
