# RainStorm

An auction house window for WoW Forever. Watch the items you care about, buy them when they come in under your price, plan and post your sales, and see exactly what you made.

![The Snipe tab](docs/images/snipe.png)

## Download

**[Get the latest release](https://github.com/karsonenns/rainstorm-releases/releases/latest)** and grab `RainStorm-<version>.zip`.

## Install

1. Close the game (or be ready to `/reload`).
2. Unzip the download into your client's `Interface/AddOns` folder. You should end up with `Interface/AddOns/RainStorm`, not `AddOns/RainStorm/RainStorm`.
3. Start the game, or type `/reload` if you're already in.
4. Open the auction house. RainStorm opens beside it. You can also open it anywhere with `/rs`.

To update, delete the old `RainStorm` folder and unzip the new one in its place. Your watch list and ledger are kept.

## What's in it

RainStorm has three tabs along the bottom of the window: **Snipe**, **Reset** and **Ledger**, plus a **Settings** screen.

### Snipe

Your watch list. Add an item, set the most you'll pay for it (the **Cap**), and press the big button. RainStorm searches your list and stops on the first deal under your cap, so the next press buys it.

- **Add items** by typing a name or id in the box at the top, or shift-clicking an item link into it, then press **Add**.
- **Scroll over a Cap, Bait or Qty cell** to change it. Hold Shift to move it ten times faster.
- **Qty** is how many you'll buy per deal. It defaults to all of them.
- **Ctrl-click** the button to skip a deal and keep scanning.
- **Auto scan** keeps looking on its own while the window is open.
- New deals flash green with a soft ping, and buys flash their row with a coin chime. Both can be turned off in Settings.
- The footer shows this visit's running totals: how long you've been at it, prices checked, what you bought and your **Profit**. Losses show in red.
- **Sell from Snipe:** right-click a row and pick **Sell...** (or Shift+right-click). You get your bag count, a quantity and a price just under the cheapest other seller. It won't default below your break-even, and posting at a loss takes a second click.

### Reset

![The Reset tab](docs/images/reset.png)

A planner for buying out the cheap end of a market and relisting higher.

- Pick an item from your bags or watch list on the left.
- Set your **Budget**, how many days you're willing to **Hold**, and your **Overrun** allowance, plus the auction length (12h, 24h or 48h).
- RainStorm shows what clearing each price rung would cost and earn: gold needed, post price, break-even and days to sell.
- Lock the plan you like, then one button walks you through it a step at a time: buy, confirm, post, and rescan to defend your price. Afterwards it scores how the plan did against what it predicted.
- Just want to post something? **Undercut** posts at a fair price in one click.

### Ledger

![The Ledger tab](docs/images/ledger.png)

Everything you bought, sold, posted, cancelled or let expire.

- Opens on **Session**, a live log of this auction house visit with the same profit the Snipe footer shows.
- Filter by **Session**, **Today**, **7d**, **30d** or **All**. The totals, chart and tables follow the filter. Tick **This character** to see just the one you're on.
- **Trades** lists every entry, newest first. **By item** rolls them up per item.
- **Pop out** (or `/rs ledger`) gives the Ledger its own window. Move and resize it next to Snipe. It stays open when the auction house closes and comes back after `/reload`. Escape closes it.

### Settings

Open it with the **Settings** button on the Snipe tab, or `/rs settings`. This is where you turn animations and sounds on or off, skip small deals (fewer than 2, 5, 10 or 20 units under your cap, or under a profit you set), and manage your watch list in bulk.

## Slash commands

| Command | What it does |
| --- | --- |
| `/rs` | Open or close the window |
| `/rs add <item> [price]` | Add an item to your watch list, optionally with a cap |
| `/rs remove <item>` | Take an item off your watch list |
| `/rs list` | Print your watch list |
| `/rs max <item> <n>` | Set how many of an item to buy per deal |
| `/rs auto [on\|off]` | Turn Auto scan on or off |
| `/rs settings` | Open Settings |
| `/rs ledger` | Pop the Ledger out into its own window |
| `/rs version` | Show which version you're running |

`<item>` can be an item link or an item id.

## Key bindings

Set these under **Options > Keybindings > AddOns > RainStorm**:

| Binding | What it does |
| --- | --- |
| Toggle RainStorm | Open or close the window |
| Next RainStorm tab | Cycle Snipe, Reset, Ledger |
| Snipe: go | Scan, buy and confirm, one press at a time |
| Snipe: scan watch list | Search your watch list |
| Snipe: post bait | Post a single unit at your bait price |
| Post: undercut | Scan, or cancel and prefill an undercut post |

## FAQ

**Does it buy anything on its own?**
No. Every buy is a key press or click from you. Auto scan only looks; it never spends.

**Where do the prices come from?**
From what RainStorm sees while you use the auction house. It remembers recent sightings and your own buys and sales. A brand new item may show "No normal price for this item yet" until RainStorm has seen it listed.

**Something looks broken.**
Type `/rs version` and send the output, plus a screenshot, to whoever gave you the addon.

**Does it work with Auctionator?**
Yes, they run side by side.

## Changes

Release notes for each version are on the [releases page](https://github.com/karsonenns/rainstorm-releases/releases).
