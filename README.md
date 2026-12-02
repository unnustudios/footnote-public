# footnote-public

The public pages for **Footnote: Story Behind Stocks**, a news reader that shows how the stocks
of the companies you follow moved after the news, on iPhone, iPad and Mac: the landing page that
advertising and posts link to, the support page and the privacy policy that the App Store listing links to.

| Page | File |
|---|---|
| Landing | [`index.html`](index.html) |
| Support | [`support.html`](support.html) |
| Privacy policy | [`privacy.html`](privacy.html) |

The app and its backend are developed in a separate, private repository. This one exists only
so those URLs can be served publicly without the source being public with them.

## How it is served

GitHub Pages, deployed by `.github/workflows/static.yml` on every push to `main`, under the app's own
domain **`footnotestocks.com`** (app ADR-0068). Plain HTML, one stylesheet, the app icon as an SVG and
the screenshots in `images/`: no Jekyll (hence `.nojekyll`), no build step, no framework, and nothing
fetched from anywhere else. Colours and icon are the app's own (Harbour, ADR-0041 in the app repository).

No cookies, no analytics script. The landing page is what ads and posts link to; how many people went
on to the App Store is counted by App Store Connect, from the `ct=website` campaign token on the App Store
link, without anything running on this site.

The custom domain is set in the repository's **Settings → Pages → Custom domain** (a workflow-deployed
site ignores a `CNAME` file), and only after the DNS records below exist, otherwise the old
`unnustudios.github.io/footnote-public/` addresses redirect to a name that does not answer yet. Once it is
set, GitHub redirects those old addresses to the same page on `footnotestocks.com`, so links already given
out keep working.

| DNS record (footnotestocks.com) | Value |
|---|---|
| `footnotestocks.com` | `CNAME unnustudios.github.io` (flattened at the apex), DNS only |
| `www` | `CNAME unnustudios.github.io`, DNS only |

The URLs for App Store Connect:

| Field | URL |
|---|---|
| Marketing URL | `https://footnotestocks.com/` |
| Support URL | `https://footnotestocks.com/support.html` |
| Privacy Policy URL | `https://footnotestocks.com/privacy.html` |

## Changing the policy

The privacy policy says what the app does, and the App Store privacy label says the same facts
in another place. **They have to agree.** The policy follows the app repository: the watchlist
and settings on the phone (ADR-0034, ADR-0036), alerts as local notifications (ADR-0042), and
news evaluation sending only article titles and feed summaries to Anthropic (ADR-0018). When
the app's handling of data changes, the policy changes with it, and so does the date at the top
of the page.
