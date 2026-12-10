# Period Based Refresh Tool

<img src="Icon/icon-128.png" alt="Extension icon" width="64">

A Chrome extension that reloads a tab at randomised intervals ("noise" around
an average), and only during a chosen period of the day.

Ordinary auto-refresh extensions reload on a fixed timer, around the clock. This
one was made for pages that should be refreshed a few times during working hours
at irregular times, so that the pattern does not look mechanical.

It is a modified copy of [lomholdt/arp](https://github.com/lomholdt/arp), the
tracking-free rebuild of Auto Refresh Plus. The popup was replaced with the
period and noise controls; most of the background logic and the options page
are inherited from that project, and the manifest still carries its name.

## How it works

The popup has three controls:

| Control | Meaning |
| --- | --- |
| **Working Period** | A two-handled slider over the hours 00 to 23 (default 9 to 17). Reloads only happen between the two hours |
| **Average Refreshes** | The average gap between reloads, in hours (default 1) |
| **Noise** | A slider from 1 to 10 (default 5) setting how far each gap may stray from the average |

Pressing Start hands those to the background page, which picks a new random gap
after every reload. The range comes from this function in `js/popup.js`:

```js
avgRefreshes = Number(getId('avgRefresh').value) * 3600;
noiseRating = Number(getId('noiseRating').value) / 10;
time_result[0] = ((1 - noiseRating) * avgRefreshes) + "-" + ((1 + noiseRating) * avgRefreshes);
```

So with the defaults (1 hour, noise 5) each wait is a random number of seconds
between 1800 and 5400, that is 30 to 90 minutes. Noise 1 gives 54 to 66 minutes;
noise 10 gives anything from zero to two hours.

While a tab is active the toolbar badge counts down to the next reload. When a
reload falls due outside the working period, the badge shows `Sleep` and the
page is left alone.

If "Refresh Predefined Page" is enabled in the options, the popup also shows a
URL field, and that URL is loaded on each cycle in place of the tab's current
address.

## Installing

1. Clone the repository.
2. Open `chrome://extensions`, switch on Developer mode and choose
   "Load unpacked".
3. Select the repository folder.

There is no build step. `package.json` only holds the upstream project's Chrome
Web Store release script, which this copy does not use.

## Project layout

```
manifest.json          Manifest V2 definition
popup.html, js/popup.js      The period, average and noise controls
js/multislider.js      Polyfill that gives the range input two handles
background.html, js/background.js   Per-tab timers, badge countdown, reload logic
js/content_script.js   Remembers scroll position across reloads; text matching for the page monitor
options.html, js/options.js  Inherited options page
Icon/, sound/, css/    Assets
```

## Limitations

- **Manifest V2.** Current Chrome releases no longer load Manifest V2
  extensions, so this needs porting to Manifest V3 before it will run there.
  Untested on anything recent.
- The working period check is exclusive at both ends: with the default 9 to 17,
  reloads happen from 10:00 up to 16:59.
- Reading the code, once a tab reaches `Sleep` no further timer is scheduled, so
  it does not wake up by itself when the working period starts again. Press Stop
  and Start to resume.
- The inherited options page still offers features the new popup does not use.
  The page monitor (notify when text appears or disappears) and the start timer
  have no controls in the popup. Auto-start still calls the scheduler with the
  upstream argument order, so it probably does not work here (untested).
- The "Average Refreshes" label is misleading: the number is the average gap in
  hours, not a count of refreshes.

## Licence

GPL-3.0. See [LICENSE](LICENSE).
