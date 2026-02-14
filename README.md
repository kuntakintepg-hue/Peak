# Peak Context Indicator

A TradingView indicator that provides **market context** (not predictions) by combining five proven trading methodologies into a single overlay with a unified dashboard.

## Methods Integrated

| Method | What It Detects |
|--------|----------------|
| **Elliott Wave** | Swing structure, impulse vs. corrective context, simplified wave count labels (1-5, A-B-C) |
| **Wyckoff** | Accumulation / Distribution / Markup / Markdown phases, Spring, Upthrust, Selling & Buying Climax events |
| **Stacey Burke** | Outside Days (bullish/bearish), Inside Days, First Trading Day of Month, NR7 Narrow Range coils |
| **W.D. Gann** | Square of 9 price levels (90°–360°), time cycle markers, proximity alerts |
| **Fibonacci** | Auto-retracement from the dominant swing, golden zone (38.2–61.8%), extensions (127.2%, 161.8%) |

## Installation

1. Open TradingView → Pine Editor
2. Paste the contents of `PeakContext.pine`
3. Click **Add to Chart**

## Dashboard

An on-chart table shows:
- Current reading for each method
- Confluence score (how many methods agree)
- Composite bias (Bullish / Bearish / Neutral)

Dashboard position and text size are configurable in settings.

## Key Features

- **Every module is toggleable** — enable only the methods you use
- **Context, not prediction** — the indicator tells you *where* you are in market structure, not where price will go
- **Outside Day highlighting** with background color + labels (OD+ / OD−)
- **First of month candle** highlighted automatically
- **NR7 detection** for range compression / expansion setups
- **Wyckoff event labels** (Spring, Upthrust, Selling Climax, Buying Climax)
- **Confluence scoring** highlights when 3+ methods agree on the same zone
- **7 built-in alert conditions** for key events

## Settings Groups

| Group | Controls |
|-------|----------|
| Module Toggles | Turn each of the 5 methods on/off |
| Color Theme | Customize every color used in the indicator |
| Stacey Burke | Outside day, inside day, NR7, first-of-month toggles |
| Elliott Wave | Swing length, swing points, wave labels |
| Wyckoff | Lookback, volume MA, phase background, event labels |
| Gann | Pivot lookback, Square of 9 levels, time cycles |
| Fibonacci | Swing lookback, level lines, labels, extensions |
| Dashboard | Position, text size |

## Alerts

- Outside Day Detected
- First of Month Candle
- Wyckoff Spring / Upthrust
- NR7 Narrow Range
- Strong Confluence (4+ methods agree)
- At Gann Level
