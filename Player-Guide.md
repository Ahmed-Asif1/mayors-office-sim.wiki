# Player Guide

You have 12 months in office. Two callers reach your desk every month, and whatever you sign shows up in *The Metropolitan Chronicle* and in the city's books.

## The four stats

| Stat | What it means | What ends a run |
| :--- | :--- | :--- |
| **Public Approval** (0-100%) | Voter trust. It also multiplies monthly tax income. | `0%` at any point is an early recall. |
| **City Treasury** ($) | Pays the $8,000 monthly upkeep, plus $3,000/mo if you took the Emergency Bond. | `$0` or below is municipal default. |
| **Personal Cash** ($) | Your private account. Starts at $5,000. | Does not end a run, but $120,000 unlocks **Flee Country**. |
| **Corruption Heat** (0-100, hidden) | Federal attention. Never shown as a number. | `85` or more triggers the Federal Raid ending. |

Heat is shown indirectly: red **BREAKING!** stories appear in the newspaper at Heat `20`, `40`, `60` and `75` with tier-specific warnings (swapping the desk newspaper to a red-banner breaking edition), and the office art, newspaper masthead (`Weather: Storm Watch`), and music shift into crisis mode at Heat `60`, Approval `<= 20%`, Treasury `<= $25,000`, or Month `10`.

## The brass tax regulator

Tax policy sits right on the mahogany desk as a five-notch brass lever whose nameplate shows the preset and monthly approval shift (for example, `Tax: Standard (0% Pop)`). Hover any notch to preview your monthly net budget before clicking. Income is calculated as `Approval x multiplier`, where the multipliers are 60, 80, 100, 140 and 180 dollars per approval point.

| Notch | Monthly Approval |
| :--- | :--- |
| Very Low | +4 |
| Low | +2 |
| Standard | 0 |
| High | -3 |
| Austerity | -6 |

Low taxes cost you money and buy goodwill. Austerity does the opposite. The settlement screen shows the actual numbers before the month advances.

## The Emergency Bond

Available once, when Treasury drops under $20,000. It adds $45,000 immediately, costs 8% Approval, and adds $3,000 to every month's upkeep from then on. It is a way out of a bad month, not a strategy.

## Executive Orders Folder (`O`)

Click the manila folder on your desk (or press `O`) to open the **Executive Orders** dossier. It holds two optional moves on a shared 3-month cooldown, plus your two emergency options:

- **Public Rally:** Spend `$15,000` Treasury to gain `+6%` Approval (shows `Needs > $15k Treasury` or `Cooldown (X mo)` when unavailable).
- **Backroom Deal:** Pocket `+$12,000` Personal Cash at the cost of `-3%` Approval and `+10` hidden Heat (shows `Cooldown (X mo)` while cooling down).
- **Emergency Bond** and **Midnight Charter (Flee):** Shown with their unlock requirements (`Treasury < $20k` / `Personal >= $120k`) and active inside the folder, on the bottom desk lip, and (for flight) by clicking **Personal (Flee!)** in the top HUD once unlocked. A brief newsprint toast across the upper desk also flashes every decision headline and unlock alert.

## Timed Urgent Calls & Follow-Up Callbacks

High-stakes crisis calls (**16 events**, including guaranteed core urgent calls in Months 2, 4, 6, 8, 10, and 12) ring with a crimson **URGENT** badge, an immediate watch-tick cue when picked up (plus a desk phone ring if waiting as Call 2), and a live **15-second countdown bar**. Freezing until time runs out prints a front-page scandal (`MAYOR FREEZES ON LIVE CRISIS LINE`), costs `-5%` Approval, and adds `+3` hidden Heat. Calls triggered by an earlier decision also carry a crimson **FOLLOW-UP** badge in the memo header.

## Archives & 8-Ending Trophy Gallery

Open **Archives** from the Main Menu or Ending Screen to switch between **Past Terms** (featuring a top career summary strip and verdict-stamped run rows) and **Trophies (X/8)**. Unlocked endings show a gold civic trophy you can click to re-read its front page and artwork; locked endings can be clicked to open a classified hint dossier explaining how to unlock them.

## Controls

| Screen | Input | Action |
| :--- | :--- | :--- |
| Any | `F11`, `Alt+Enter`, or HUD `Full` / `Window` | Borderless fullscreen / windowed (2x crisp text) |
| Gameplay | `M` or click `Mute` in HUD | Mute music and effects (not while typing a name) |
| Main menu | Type, `Backspace`, `Enter`, click | Name, Slot 1-3, `Enter` to Resume or Play, How to Play, Blind Mode, Archives (`Esc` cancels `Confirm New?`) |
| Office hub | Click `?`, `F1`, or `/` | Open the Mayor's Briefing guide (`Space`, `Enter`, `Esc`, or outside click to close) |
| Office hub | `P` / `C`, click phone, or click bottom call prompt | Answer the next call |
| Office hub | `Left` / `Right`, `[` / `]`, or click a notch | Slide the brass tax regulator |
| Office hub | `O`, or click the Orders folder (`1`-`4` inside) | Open the **Executive Orders** dossier (Rally, Deal, Bond, Charter) |
| Office hub | `N`, or click the newspaper | Open the Chronicle |
| Office hub | `Space` / `Enter`, or click End Month | Settle the month (click a desk toast anytime to dismiss it early) |
| Office hub | Click **Emergency Bond** / **Flee Country** | Appears on the bottom lip (and inside Orders) once unlocked; clicking **Personal (Flee!)** in HUD also opens flight |
| Settlement modal | Click inside/outside, `Space`, `Enter`, `Esc` | Start the next month |
| Call screen | Click memo / `Space` / `Enter` while typing | Skip typewriter reveal instantly |
| Call screen | Click a card, `1`-`4`, or `Up`/`Down` + `Enter` | Focus and sign that directive |
| Call screen | `H` or click the button | Toggle Blind Mode |
| Newspaper / Archives | `Left` / `Right`, `PageUp` / `PageDown`, Mouse Wheel, `Esc` | Scroll pages, close (outside click closes Newspaper and Trophy modal; **Clear All History** uses 2-step `Confirm Clear?`) |
| Ending screen | Click, `Enter`, `Space`, `Esc` | Back to the menu or the Archives |

## The eight endings

| Ending | Condition |
| :--- | :--- |
| Municipal Default | Treasury reaches `$0` or below |
| Recalled Early | Approval reaches `0%` before Month 12 ends |
| Federal Raid | Heat reaches `85` |
| Airport Escape | Click **Flee Country** with Personal `>= $120,000` and Heat `< 75` |
| Caught Fleeing | Click **Flee Country** with Personal `>= $120,000` and Heat `>= 75` |
| Honest Re-Election | Finish Month 12 with Approval `>= 55%` and Heat `< 40` |
| Corrupt Re-Election (*Crooked Mayor Keeps City Hall*) | Finish Month 12 with Approval `>= 55%` and Heat `>= 40` |
| Voted Out | Finish Month 12 with Approval `< 55%` |

When two conditions overlap, the game checks in a fixed order: bankruptcy, then early recall, then the federal case, then the player's flight, then the election.

## Survival notes

- Read the budget line before ending a month. If upkeep is bigger than tax income, you are losing money even when nothing dramatic happens.
- Corruption is quiet until it is not. A choice that looks free usually adds Heat.
- Blind Mode hides the stat previews. The story reads better, but the numbers get harder.
- Each save slot keeps its own decision log and run history, so you can compare runs later in the Archives.
