# Testing a build on a real device

The live recipe is never the test surface. Fork it, point the fork at a
pinned commit, and leave the published recipe alone until the fork has
rendered what you expect.

There are two separate things worth testing, and they are not the same
test:

| | what it proves |
|---|---|
| **A. End state** | the new texts, sprites and layouts are right |
| **B. Rollout step 1** | existing users survive the transitional markup |

B is the one that carries risk for other people. A is the one you look at.

## Pinning

`lang/*.json` is fetched by TRMNL at poll time, so the device reads
whatever the polling URL points at. For a test of unmerged changes, first
commit and push them to your GitHub fork; uncommitted local files are not
available to TRMNL. Then pin the texts URL to that commit on jsDelivr:

```
@main                                          moving published build
@<SHA>                                         immutable commit in your fork
```

**Pin a beta to a commit SHA, never to a branch.** A branch moves under
you the moment anyone pushes, and jsDelivr caches it for up to 12 hours, so
a branch-pinned beta can be stale. A SHA keeps the test tied to the exact
files you pushed.

The checked-in polling URL points to `nikokoren/what-to-wear`. That is
right for the published recipe, but it will not serve a new language or
other unmerged files from your fork. For a beta, replace that owner/repo
with your GitHub fork and the pushed commit SHA. In this checkout the
GitHub remote is `hradyho/what-to-wear`.

The markup loads sprites from the original repo, so unchanged artwork
continues to work in a fork. If you are testing changed sprites, change
`sprite_base_url` and `error_sprite_url` in the test markup to point to
your fork and the same commit.

## A. Testing the end state

1. **Fork the recipe.** TRMNL > Plugins > What to Wear > Fork. A fork
   receives no updates from the published recipe, which is what you want —
   it also means nothing you do here can reach anyone else.

2. **Update the test fork's form fields** from `config/settings.yaml`,
   including the weather-source selector and WeatherAPI key field. TRMNL
   settings are edited by hand; changing this YAML does not publish the
   fields automatically.

3. **Set two polling URLs** from `config/polling_urls.txt`, in that
   order. Keep the first conditional provider URL unchanged. In the second
   URL, replace `nikokoren/what-to-wear@main` with your fork and pushed
   commit SHA. Weather is `IDX_0`; phrasing is `IDX_1`.

   The first URL selects one provider: Open-Meteo needs no key; WeatherAPI
   needs your own key in the form. `lat_lon` and the legacy coordinates are
   both supported. The Open-Meteo request includes `weather_code` in both
   current and hourly data.

4. **Paste `src/shared.liquid`** into the shared markup, and each of
   `src/views/*.liquid` into its matching view.

5. Select Open-Meteo and **Force Refresh**. Then select WeatherAPI.com,
   enter your key, and Force Refresh again. Do not include a real key in
   commits, screenshots or shared logs.

If the tip is missing but the outfit still draws, the texts URL is the
problem, not the markup — a `lang/*.json` that does not parse leaves
`texts` nil, and the markup renders the picture with no words rather than
erroring. Fetch the URL yourself and pipe it through a JSON parser.

## B. Testing rollout step 1

This is the step that touches real users, so it is worth seeing once.

1. On a second fork, set **one** polling URL — the conditional provider
   line only. Leave Weather data source set to Open-Meteo for this test.
2. Paste `src/shared.transitional.liquid` as the shared markup.
3. It must render exactly what the current published recipe renders,
   because it carries the pre-rewrite corpus embedded in it.

`tools/render_test.py` already proves the two markups agree line for line,
but this confirms it against TRMNL's own Liquid rather than python-liquid.

## Testing WeatherAPI.com

Open-Meteo remains the default and does not need a key. To test WeatherAPI,
select it in the plugin settings and enter your own WeatherAPI.com API key.
The key is sent to WeatherAPI.com in the polling URL; do not put a real key
in this repository or a shared screenshot. The conditional polling URL
requests only the selected provider, and its response remains `IDX_0`.

The test recipe is separate from the GitHub fork: forking a TRMNL recipe
does not copy or publish GitHub files. The markup is pasted into the TRMNL
editor, while the texts URL fetches the JSON from GitHub/jsDelivr.

## Seeing more than today's weather

A device shows one scenario per day, and `perfect` is half of all renders,
so waiting for `arc_colder` to happen naturally is not a test strategy.

Change the location field and force refresh. Real forecasts, real payload
shapes, and it exercises bands the local weather will not reach:

| for | try |
|---|---|
| `very_hot`, `w_water`, `c_relief` | Dubai, Phoenix |
| `extra_cold`, `freezing`, snow | Reykjavík, Yellowknife |
| southern-hemisphere seasons | Sydney, Wellington |
| steady rain, `stays_wet` | Bergen, Glasgow |

Set `location_label` to something recognisable so you can tell at a glance
which city produced the screen you are looking at.

## What to look at

- **Sprites render as pictures, not as the word "Outfit."** Alt text means
  a 404. `tools/check_sprites.py --remote` should have caught it first.
- **The tip fits.** Long temperature line plus a rain fragment is the worst
  case; `tools/check_combinations.py` bounds it, the device confirms it.
- **All four layouts.** full, half_horizontal, half_vertical, quadrant.
- **Both languages**, and sarcasm 0, 10 and 11.
- **The bottom bar**, shown and hidden.
- **The error screen** — point the weather URL at a broken host for one
  refresh.

## Putting it back

The fork is disposable: delete it. The published recipe was never touched,
so there is nothing to revert there.
