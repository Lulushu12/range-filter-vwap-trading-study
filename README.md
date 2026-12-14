# Range Filter / VWAP Trading Study

## Multi Anchored VWAP (`indicators/multi_anchored_vwap.pine`)

A TradingView Pine Script v6 indicator that draws up to 10 VWAPs anchored to
dates/times you paste in. It's meant for event-driven anchors in 24/7 markets
(CPI, FOMC, liquidations, listings, etc.).

### Install

1. Open the Pine Editor in TradingView.
2. Paste the contents of `indicators/multi_anchored_vwap.pine`.
3. Click "Add to chart".

### Adding an anchor

1. Open the indicator settings.
2. Under **Settings**, set **Timezone of pasted times** to the timezone your
   source uses (economic calendars are usually `America/New_York`).
3. In a **VWAP n** group, tick **On**, give it a label and paste the anchor in
   the format `YYYY-MM-DD HH:MM`, e.g. `2024-03-12 08:30`.
4. Optionally paste an **End** time in the same format. Leave it blank to run
   the VWAP to the present.

If a slot is on but its input is wrong (bad format, impossible date, end before
anchor, anchor older than the loaded chart history), a red box in the top-right
corner of the chart says which slot and why. A slot never fails silently.

### Calculation modes

- **Precise** (default): uses intrabar data (default 1m) so the anchor bar only
  counts volume from the anchor time onward, and each chart bar is summed from
  its intrabars. TradingView caps intrabar history (100K bars on non-professional
  plans, about 69 days of 1m data). A VWAP whose anchor is older than that falls
  back to chart bars and its label is prefixed with `~`. A higher intrabar
  timeframe (e.g. 5m or 15m) reaches further back at some cost in precision.
- **Fast**: chart bars only. On the anchor bar, volume is weighted by the share
  of the bar that comes after the anchor time.

### Visibility

**Only show on timeframes** limits every VWAP, band and label to a chart
timeframe range (e.g. 5m to 4H). Alerts keep working on every timeframe.

### Bands

Each slot has a **Bands** toggle. Bands are VWAP ± (multiplier × volume-weighted
standard deviation since the anchor). The multiplier and fill are global.

### Alerts

1. Pick **Alert on**: Cross, Touch or Both.
2. **Touch distance %**: a touch fires when the bar's high/low range enters
   VWAP ± that percentage. It fires once on entry, then stays quiet until price
   leaves the zone and comes back.
3. **Cross timing** and **Touch timing**: `Bar close` (confirmed, later) or
   `Intrabar` (real time, can fire on a wick that reverses).
4. Create one TradingView alert on the indicator with the condition
   **Any alert() function call**. It covers all enabled VWAPs, and the message
   names the VWAP that triggered.
