# Automation

Recurring job that keeps Centre Pullz current. Runs weekly. The site is a
bilingual (EN/ZH) database of Merry☆An's crane-prize centre-of-gravity
measurements — no other source.

Everything below is free: no paid X API, no auth.

## 1. Collect tweet IDs

**Use the Wayback Machine CDX index, not X.** X's own pagination is limited,
requires a logged-in browser, and walls anonymous access. The Internet Archive
has the account indexed and returns the whole history in one request:

```
http://web.archive.org/cdx/search/cdx?url=twitter.com/6eS8Jm4YNJpPA2D/status/*&output=text&fl=timestamp,original&collapse=urlkey
```

Note `twitter.com`, not `x.com` — the archive is indexed under the old domain
(the `x.com` prefix returns almost nothing). As of 2026-09-27 this returned
**9,748 tweet IDs** spanning 2019-12 → present, with the snapshot timestamp for
each, which step 2 needs.

Tweet IDs are Snowflake IDs, so you can date-filter before fetching anything:
`((id >> 22) + 1288834974657)` is the post time in epoch ms.

**Where the backlog actually is.** As of 2026-11-15, sorting unseen IDs
newest-first and walking them: candidates 0–1060 (2026-08-20 → present) yield
almost nothing new — that window is harvested out, and the few `＃重心情報`
posts left in it are recolour announcements with no measurements. The real
backlog starts around candidate 1060 (2026-08-15 and older), which returned 98
measurement posts in its next 1,200 candidates, nearly all in the older `▶️`
layout. Start a backfill pass there rather than re-walking the recent window.

For the last day or two — too recent to be archived — `curl https://x.com/6eS8Jm4YNJpPA2D`
still embeds the ~5 most recent IDs.

## 2. Fetch each post

**As of 2026-12-19 the syndication endpoint below answers 403 to every
request** — don't build on it. The archived snapshot (next paragraphs) is
enough on its own: it is X API v2 JSON carrying `data.created_at`,
`data.author_id` (Merry☆An is `922940351316291584`), `data.id` (compare to the
requested id to drop retweets), `data.note_tweet.text` (full body) and
`includes.media[].url` (the annotated COG photo for `diagramUrl`). Parse it with
a JSON parser rather than the regex below.

**Wayback throttles hard per IP.** Ten parallel workers got ~34 replays/min for
two minutes, then every request hung until the workers were stopped for ~90s.
Three workers with a 4s pause per request ran steadily but only at ~4–8/min, so
budget roughly an hour per 300 candidates and screen the newest window first.
Use a short (~25s) timeout and treat a hang as throttling (back off ~30s), not
as a dead capture.

`curl "https://cdn.syndication.twimg.com/tweet-result?id={ID}&token=x"` (no
auth) gave `created_at` (UTC — add 9h for JST `publishedAt`), `text`, and
`mediaDetails[].media_url_https` (the annotated COG photo).

**This endpoint truncates long posts.** The response carries a `note_tweet`
field, but it holds only an id — never the text. Computing the "real"
syndication token doesn't help either; the response is identical.

To get the full body, fetch the archived snapshot using the timestamp from
step 1:

```
http://web.archive.org/web/{TIMESTAMP}id_/https://twitter.com/6eS8Jm4YNJpPA2D/status/{ID}
```

**The `id_` suffix on the timestamp is required.** Without it the archive
wraps the snapshot in its own HTML toolbar page and you get no JSON at all —
silently, with a 200.

The archived page is a JSON API response (X API v2 shape) containing the
complete post. Extract it with
`"note_tweet":\{.*?"text":"((?:[^"\\]|\\.)*)"` and JSON-unescape the capture;
`note_tweet` is often `{"entities":{}}` and the tweet's own full-length
`text` field follows it immediately, so the same regex works either way.

The response has no charset header, so HTTP clients that guess Latin-1 (e.g.
PowerShell's `Invoke-WebRequest.Content`) will mojibake it. Read the raw bytes
and decode as UTF-8.

Wayback rate-limits under load; back off and retry rather than hammering it. It
also goes fully offline for stretches, answering **503** with an
"Internet Archive services are temporarily offline" HTML page — including for
CDX. Retry with backoff; it came back after ~1 minute on 2026-10-11.

Don't accept a snapshot on size or status alone. Even with `id_`, a flaky
archive can hand back the Wayback toolbar HTML with a 200, so check the body
actually contains `note_tweet` / `"full_text"` before using it.

**Never pick the body by length.** The archived `note_tweet.text` is often a few
characters *shorter* than the syndication `text` while carrying strictly more
content, because it has no trailing `https://t.co/…` URL. A "prefer the longer
string" guard therefore keeps the truncated body and silently drops the last
COG axis — on 2026-10-11 that cost the left/right line on YORUICHI SHIHOIN,
KISUKE URAHARA, 千燈ゆうひ and both ダンシングポチタ. Always prefer the archive
body when it starts with `＃重心情報`, and sanity-check the axis count: these
posts almost always carry three `🟨` lines, so two is a red flag.

**Fetch the archive body for every post — don't try to detect truncation.**
Syndication usually truncates with **no marker at all**: it cuts mid-word and
appends the trailing `https://t.co/…` link, so the body reads as if it ended
normally. On 2026-11-09 a run that only fetched the archive when `text`
contained `…` would have written 24 of 25 entries with one or two of the three
axes missing (and 13 with the whole `【Box size】` line gone) — every one of
them came back complete from the archive. A `…` inside `text` does prove
truncation; its absence proves nothing.

`https://publish.twitter.com/oembed?url=<tweet url>` also marks truncation with
a trailing `…`, but it caps its *own* render at roughly 200 characters of body,
so a trailing `…` there proves nothing either. Likewise `"note_tweet" in
response` is not a truncation signal: it is usually just `{"entities":{...}}`.

In the archived JSON, a trailing `https://t.co/…` in `data.text` is **not** a
truncation sign by itself — short posts end with their photo link too. The
rule is: if `data.note_tweet.text` exists, the post is long and that field is
the full body; if `note_tweet` has no `text` (just `{"entities":{}}`), the post
is short and `data.text` is already complete (`display_text_range` ends right
before the photo link). Seen 2026-12-19 on `2131335321233297776` (SF6 リュウ)
and `2127247237877318069` (けいおん！ 中野梓), both complete short posts.

If a post is still truncated and has no snapshot yet (i.e. posted in the last
day or two), **skip it** — the next run will pick it up. Dedupe is by
`sourceUrl`, so a thin entry written now is never corrected later.

**Some older captures replay as 404** even with `id_`. CDX lists them like any
other capture (the default `fl` doesn't include `statuscode`), and the 404 body
is Wayback's own HTML, not JSON — so the `note_tweet` check above catches it.

**Treat a 404 replay as transient, not permanent.** On 2026-10-11 the IDs
`2083107288311836966`, `2084579076745101602` and `2085285259218964907` all
404'd and were written off as unharvestable. On 2026-11-15 the first and third
replayed complete bodies with three axes each and were harvested normally; only
`2084579076745101602` still 404s. So skip a 404 for the current run and let a
later run retry it, rather than recording the ID as dead.

**Skip retweets.** Merry☆An re-posts their own measurement tweets, and
syndication silently resolves a retweet to the original: ask for the RT's id
and you get the *original's* `text`, which starts with `＃重心情報` and passes
the filter. The tell is `id_str !== <the id you asked for>`; `created_at` is
the original's too. Writing one would duplicate an entry under a second
`sourceUrl`. The archived snapshot of an RT starts `RT @6eS8Jm4YNJpPA2D:` and
is truncated, so it is useless anyway.

## 3. Filter

Keep only posts whose text **starts with** `＃重心情報`. That is the structured
measurement format the schema expects.

Do not match on `重心情報` appearing anywhere, which also catches:

- `【獲得個体の重心情報】` — an older prose review format with no structured
  fields. Not usable as-is.
- Companion photo posts and replies that quote a measurement post.

Also skip `＃重心情報` posts that carry no measurements at all — recolour/
re-release announcements pointing at a previously measured prize. Without COG
data the play tips would be ungrounded.

**Dedupe by `sourceUrl`** against `src/content/prizes/*.md` before doing any
work — never re-add an existing tweet URL.

## 4. Parse

- Prize name (the lines after `＃重心情報`)
- `【Figure size】` e.g. `21cm` or `16×12cm`
- `【Box weight】` e.g. `405g` (qualifiers like 箱やや重め → note, not the value)

  **Posts from early July 2026 and earlier use an older layout**: `▶️` as the
  COG bullet instead of `🟨`, and Japanese field labels — `【重量】` for box
  weight, `【箱サイズ】` for box size, `【フィギュアサイズ】` for figure size.
  Same semantics, same parse. Match both sets of markers: on 2026-11-09 a
  `🟨`-only axis counter reported zero axes for 11 genuine measurement posts
  and they were nearly discarded as announcements.
- `【Box size】縦H×横W×奥行Dcm` → `H × W × Dcm (H×W×D)`
- COG lines `🟨裏/上/右/左/中/表…` (㍉ = mm, ㎝ = cm). Ranges like
  `上2.5㍉〜7.5㍉重心(5㍉幅動)` keep both ends and the play figure.

  **These values are offsets from the box's CENTRE, not distances from a wall.**
  The `幅動` figure proves it: `下2.75cm〜上2.5㍉重心(3cm幅動)` only sums to 3cm
  measured from the centre (2.75 + 0.25); from the walls of a 20cm box it would
  be 17cm. Same for `左2.5㍉〜右7.5㍉側重(1cm幅動)`. When both ends are on the
  same side of centre, `幅動` is their difference instead. It also matches
  Merry☆An's own `※裏表は中重心に近い裏` notes — a 2.5㍉ reading is described as
  *close to centre*, which it is not if measured from a wall.

  So `上5㍉重心` = 5mm above centre (≈ H/2 + 5mm off the floor), **not** 5mm below
  the lid. Write `5mm above centre` / `重心偏上5mm`, and for ranges
  `2.75cm below to 2.5mm above centre (≈3cm play)`.

  The whole database was converted to this reading on 2026-10-24: all 161
  entries' `cog` blocks were regenerated from their source posts and every
  `tipEn`/`tipZh` rewritten. That pass also restored 26 entries that had been
  written with only one or two of the three measured axes, because the archive
  body was truncated when they were first harvested — so if an entry looks
  thin, re-fetch the post before assuming the post itself is thin.
- Notes: `箱はいれ方で個体差あり` (individual differences by packing),
  `箱中はほぼ動かない` / `ブリスターで…動く` (internal movement)

## 5. Manufacturer and official image

Identify the maker from the brand, then confirm on that maker's **own**
catalogue site. Verified working routes:

| Maker | Search | Image |
|---|---|---|
| Banpresto | `https://bsp-prize.jp/search/?kw=<kw>` (server-rendered; the param is **`kw`** — `keyword` is silently ignored) | `og:image` on `/item/<id>/`, via curl |
| Furyu | `https://furyuprize.com/search?keyword=<kw>` (server-rendered) | results embed `<img src=".../prz/pi-main-<id>.webp" alt="<name>">` directly |
| Sega | `https://segaplaza.jp/search/?q=<kw>&type=prize` (needs a browser — JS-rendered) | `og:image` on `/prize/<CODE>/`, readable by curl (path is `images-v3`) |
| Taito | `https://www.taito.co.jp/api/Prize/?date=&isDesc=true&keyword=&limit=100&offset=<n>&sortName=TaitoPrizeRank` — JSON, curl-friendly; page with `offset`. **Only ~178 records: current stock only**, useless for backfill. `keyword` and `date` are accepted but both ignored. For anything older use `/api/PrizeProduct/?aspMemberID=0000000002&isDesc=true&limit=100&offset=<n>&sortName=TaitoPrizeRank` — the **full catalogue, ~6,600 records back to 2007**; filter locally on `ProductName` | `/api/Prize/`: `BaseShoppingProductData.ImageName01` → `https://www.taito.co.jp/Content/images/zone/prize/<name>`. `/api/PrizeProduct/`: use `ImageFullPathName01` as-is (different path, `/zone/2/item/201407/<uuid>_p_01_ja.jpg`) |
| GENDA GiGO Entertainment | `https://www.gigo.co.jp/search?q=<kw>` (server-rendered, curl-friendly; `/prizes/?s=` is **ignored**) | no usable `og:image` — the product shot is `https://assets.gigo.co.jp/img/prizes/<slug>.jpg`, found in the `/prizes/<slug>` HTML |
| Konami Arcade Games | **`https://p.eagate.573.jp/game/prize/collection/top/index.html`** — コナミプライズコレクション, their own prize site. No search; it is a dated feed of every prize item, newest first, going back years. Needs a browser (the item cards are JS-rendered; curl gets only the nav). Match on the release date — it lines up with Merry☆An's post date — then open the item. Reached from `konami.com/arcadegames/products/search/?cat=am&platform=prize` → コナミプライズコレクション | `/game/prize/collection/prize/index.html?prize_sno=<n>` carries the product name and one `<img>` at `https://p.eagate.573.jp/game/prize/collection/img/prize/item/item_<YYYY>/<MM>/<n>_1.jpg`. Also JS-rendered — read it from the live DOM, not the HTML source |
| System Service | **`https://fans.co.jp/`** is their own site. No catalogue or search — only a paged news feed at `/topics/` and `/topics/?p=2..5` (server-rendered, curl-friendly), roughly one page per two months. Grep the listing HTML for the character or brand name | the article thumbnail `https://fans.co.jp/data/photo/topics/t/<n>.jpg` on `/topics/detail.php?id=<id>` **is** the product shot. (`/topics/img/SS<n>_1` is the same shot at full size, extensionless but served as `image/jpeg`.) Older items also appear on `taito.co.jp/Content/images/zone/prize/…` while in stock |

Banpresto's own item page is authoritative over the filename: `/item/2853195/`
is 御影玲王 but its `og:image` is `2853194_a.jpg`. The search listing carries
the same (crossed) pairing, so either source is fine — just never guess the
image filename from the item id.

Banpresto thumbnails come out of the search listing at `250w_250h`; swap that
segment for `500w_500h`. The path gained a `/bae/` or `/bnpm/` directory for
2026.10 items, so take the `src` verbatim and change only the size.

**Trap:** `taito.co.jp/prize/<id>` pages list prizes *available in Taito
arcades*, including other makers' products. They do not establish the
manufacturer. にゃーるずこれくしょん appears there but is Banpresto. The
`/api/Prize/` records above carry a `MakerName` field, which *does* settle it
(`（株）タイトー` for Taito's own).

**Trap 2:** `Fluffy Puffy` looks like a Furyu plush line but is **Banpresto** —
furyuprize.com returns 0 results for ポチタ / チェンソーマン, bsp-prize.jp has the
item. Furyu's search only indexes current items, so a 0-result Furyu search is
not evidence either way; confirm on the other makers' sites before concluding.

Brand → maker, confirmed so far:

- **Furyu** — ぬーどるストッパー, BiCute, Exc∞d, Trio-Try-iT, サマードレス, ムチュート,
  melffy figure
- **Banpresto** — Grandista, MAXIMATIC, MAXIMATICPLUS, MATCH MAKERS,
  History Box, Mometria, GLITTER&GLAMOURS, ESPRESTO, SOFVIMATES,
  Eternal Romance, フィギュア-sweets flavor-, 英雄勇像, おすわりフィギュア,
  にゃーるずこれくしょん, Fluffy Puffy, THE AMAZING HEROES, VIBRATION STARS,
  BoC'z, BLOOD OF SAIYANS, ダンガンロンパ１・２ Reload,
  HUNTING ARCHIVES, フィグライフ, BANPRESTO EVOLVE, -Relax time-, Glasscape,
  Holiday Memories, Memorable Saga, 忍界造形列伝, ソフビフィギュア,
  俺たちのフィギュア, ～五影集結…!!～, Portrelic, and Dragon Ball / JoJo
  goods prizes (ティッシュケース, 超神水入れセット, コンティニュー矢印ライト)
- **Sega** — Luminasta, XStellar, Yumemirize, FIGURIZMα, XrossLink, XrossLinkMAX,
  ハイプレミアムフィギュア, ちょこのせ, テルマエ・湯～とぴあ, GigantiX
- **Taito** — Aqua Float Girls, Desktop Cute, Coreful, AMP+, T-most, Ravitier,
  MOFLOCK
- **System Service** — Vivit, One-Seventh Carat, BRILLIANT
- **GENDA GiGO Entertainment** — anything marked GiGO限定 / ～GiGOグループのお店限定～
  (ぶいすぽっ！スケールフィギュア, ハイグレードフィギュア)
- **Konami Arcade Games** — コナミプライズコレクション, and the series under it:
  フィギュアコレクション, ふぃぐきゅーぶ, ですくぷっと, Masquerade, 武(もののふ),
  Equal Arts, デスクトップアーケードコレクション

**Trap 3:** `gigo.co.jp/prizes/<slug>` is GiGO's *store* listing and carries
other makers' products too — same trap as taito.co.jp/prize/. It only
establishes the maker for items marked GiGO限定 / ～GiGOグループのお店限定～.
名探偵コナン XrossLink has a GiGO page but is Sega.

**An unrecognised maker is never a reason to skip a post.** Every `＃重心情報`
post with measurements gets an entry. If the brand isn't in the table, find the
maker's own site and add a row — that is how the Konami row above came to
exist. The four `METAL GEAR SOLID Δ: SNAKE EATER フィギュアコレクション` posts
(`2080325891637547273`, `2080326319758516530`, `2082762208300462270`,
`2082763222126612702`) sat unharvested from 2026-07 to 2026-11-15 on the
mistaken belief that （株）コナミアーケードゲームス had no public prize catalogue.
It does — see the Konami row. If a maker genuinely cannot be confirmed after
looking, still write the entry: use the tweet's own photo credited to Merry☆An
and leave `manufacturer` as the brand name, then flag it in the run report.
Never silently drop the post.

**Trap 4:** Furyu's search only indexes items currently in rotation, so a prize
from a few months back returns 0 results even though the brand is unmistakably
Furyu (seen 2026-11-09 on STEINS;GATE 牧瀬紅莉栖 and NIKKE バイパー, both
ぬーどるストッパー). The brand table above still settles the manufacturer —
don't let a 0-result search talk you out of it. Two archive routes usually
recover the image anyway:

1. **Name → code.** Archived snapshots of `furyuprize.com/schedule` list
   upcoming prizes with their item codes, so crawling those snapshots builds a
   name→code map covering items long gone from the live search.
2. **Code → real image URL.** Fetch the archived `furyuprize.com/item/<code>`
   page and read the actual `/files/images/prz/...` `src` out of it. Do **not**
   construct the filename: `pi-main-<code>` is `.webp` for some items and
   `.jpg` for others (21108 and 21111 are both `.jpg`, and the `.webp` guesses
   404'd). The live CDN still serves these files even when the item page itself
   is a 404, so a recovered URL works.

Neither route is guaranteed. On 2026-11-15 ぬーどるストッパーフィギュアプラス
－獅白ぼたん－ (2026-07) was missing from the live search, absent from every
archived `schedule` snapshot in 2026-06…2026-10, and unreachable by code: the
hololive batch around it (22374–22379) is contiguous and contains only the
百鬼あやめ noodle stopper plus plushes, so 獅白ぼたん sits elsewhere. Note also
that `furyuprize.com/item/<code>` is **JS-rendered** — the HTML carries the
`/files/images/prz/...` URLs but no product name, so a code probe can confirm
that an item exists and get its image, never that it is the item you want.

When neither route finds the item (seen on STEINS;GATE 牧瀬紅莉栖, NIKKE
バイパー, ローゼンメイデン 真紅, HUNTER×HUNTER ヒソカ and 獅白ぼたん), write the entry with
the tweet photo credited to Merry☆An. `imageUrl` and `diagramUrl` then point at
the same picture — acceptable, but flag it in the run report.

For System Service, `/topics/detail.php?id=<id>` lists each product with its own
`SS<n>` code in text order; `https://fans.co.jp/topics/img/SS<n>_1` is that one
product's shot, which beats the article thumbnail when a topic covers several
prizes. Check the picture matches the character before using it — the order of
the `SS` codes in the HTML follows the order the products are described, but
nothing ties a code to a name explicitly.

Set `imageUrl` to the official product image and `imageCredit` to
`Photo via <Maker> (<domain>)`. Verify it returns HTTP 200 with an `image/*`
content type. If the maker can't be verified, fall back to the tweet's own
photo credited to Merry☆An.

`diagramUrl` = the tweet's annotated photo (`mediaDetails[0].media_url_https`),
`diagramCredit` = `Diagram via Merry☆An (x.com)`.

## 6. Translate, write tips, emit

- Translate the prize name → `titleEn` / `titleZh` (keep `titleJa` original).
  Match existing conventions — check a sibling entry from the same line first.
- `cog[]` — one bilingual `{en, zh}` line per measured axis
- `noteEn` / `noteZh` — translate the remarks faithfully, no embellishment
- `tipEn` / `tipZh` — play tips grounded in the measured COG: where to aim,
  push vs tilt, honest caveats. **Write for someone new to crane games** —
  plain language, explain *why*, no jargon like "profile" or "pinned axis".
  2–4 sentences each.
- One `.md` per post at `src/content/prizes/YYYY-Www-slugified-title.md`
  matching `src/content.config.ts`. `publishedAt` in JST; the filename week is
  the ISO week of that date.

## 7. Build and release

`npm install` if `node_modules` is missing, then `npm run build` (schema errors
fail loudly — fix them). Commit `add: <week label> — <count> new entries` and
push to `main`. Cloudflare redeploys automatically.

Report: count of new entries, their titles, the commit hash, and roughly how
many measurement posts remain un-harvested.
