# Merge-O-Mart - iPhone beta

**Tomorrow's Shop, Today!**

[![This beta](https://img.shields.io/github/downloads/yodahlorian/merge-o-mart-beta/latest/total?label=this%20beta&color=2ba6a0)](../../releases/latest)
[![Earlier betas](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fyodahlorian%2Fmerge-o-mart-beta%2Fmain%2Fdownloads.json&query=%24.retired&label=earlier%20betas&color=6a7f99)](downloads.json)

Downloads count AltStore / SideStore installs and direct downloads together.

A retro-future roadside rocket stop, a fast-talking salesbot named SAL, and a board full of things to merge. Tap the machines,
merge two of the same into something better, and keep a frontier full of odd customers outfitted. Beta by **Devious Developments**.

**Play on PC:** [github.com/yodahlorian/merge-o-mart](https://github.com/yodahlorian/merge-o-mart/releases/latest)
**On Android:** the [android release](../../releases/tag/android) holds the .apk (open it on your phone; updates install over it).

## Install with SideStore (updates itself)

1. In **[SideStore](https://sidestore.io)** -> **Sources** -> **+**, add this source:
   `https://raw.githubusercontent.com/yodahlorian/deviousdevelopments/main/source.json`
2. Open **Devious Developments** -> **Merge-O-Mart** -> **Free / Get**. New betas show up as updates.

## Or AltStore

Add the same source in **AltStore** -> Sources -> +. It works exactly like SideStore.

## Or Sideloadly (Windows / macOS)

1. Install **[Sideloadly](https://sideloadly.io)** on your computer (Windows also needs iTunes from apple.com, not the Microsoft Store).
2. Download the newest `MergeOMart-<version>.ipa` from **[Releases -> Latest](../../releases/latest)**.
3. Plug your iPhone in with a cable, unlock it and tap **Trust** if it asks.
4. Open Sideloadly, drag the `.ipa` onto it, enter your Apple ID and press **Start**.
5. On the phone: **Settings -> General -> VPN & Device Management** -> tap your Apple ID -> **Trust**.
6. iOS 16 and newer: **Settings -> Privacy & Security -> Developer Mode** -> on (the phone restarts).

Each new beta replaces the file (one release, one file).

## How to play

Tap a machine to make stock. Drag two of the same item together to merge them into the next one. Fill the orders at the top.
Cobwebbed items are freed by merging the same item onto them.

## Changelog



### 0.2.23 - 2026-12-22

- FIX: event items could be put in Storage from the event board, and Storage only ever empties onto the main board, so they got stuck. The Store button is gone on the event board, and any event items already stuck in Storage or on the main board go back to the event board (or turn into coins if that event is over).
- Family colours are now a glowing border around the square instead of a halo behind the item. Machines glow strong, their items softer.
- Every family's art is recoloured in its family colour, machines and items alike: drinks blue, food green, weapons red, gear orange, rides yellow, robots purple. You can tell a family at a glance.
- Atomic Boosters and Atom Splitters stack: drop one on another of the same kind and they share one square (the square shows how many). Each use spends one.

### 0.2.22 - 2026-12-17

- FIVE NEW WEEKLY EVENTS: LUNAR BAKE-OFF (Gloria's Moon Oven, pies up to the golden spoon), THE SCIENCE FAIR (Volta and Quill's Lab Bench, beakers up to the blue ribbon), RADIO QUIZ NIGHT (SAL's Quiz Radio, question cards up to the golden mic), ROBO-PET SHOW (Penny's Pet Dryer, robo-pets up to the golden pup) and ROCKET DERBY (Dash's Launch Pad, checkered flags up to the derby cup). Twelve weekly events now take turns.
- NEW SEASONAL EVENT: MARTIAN HARVEST FESTIVAL (opens Oct 17), two weeks at the festival with its own board and energy (candy corn). A pumpkin patch and a candy cauldron (8 levels each), Pumpkins and Treats chains (10 tiers each), 12 tasks with the cast, and a witch hat for SAL. That completes the calendar: eight seasons a year.
- KEEPSAKE MACHINE RANK 8: the Cider Press. Merge two rank-7 keepsake machines to reach it.
- Library: every new event, chain and machine is listed.

### 0.2.21 - 2026-12-17

- NEW WEEKLY EVENT: COMET PETE'S GOLD RUSH. Pete's Sluice Cart pans for gold: merge nuggets up to the mother lode. Seven weekly events now take turns.
- NEW SEASONAL EVENT: SPACE RACE SUMMER (opens Jul 1), two weeks on the launch pad with its own board and energy (countdown). A parts lathe and a fuel pump (8 levels each), Rocket Parts and Fuel chains (10 tiers each), 12 tasks with the cast, and a flight cap with goggles for SAL.
- KEEPSAKE MACHINE RANK 7: the Launch Tower. Merge two rank-6 keepsake machines to reach it.

### 0.2.20 - 2026-12-16

- NEW WEEKLY EVENT: ZORBLATT PHOTO WEEK. The Zorblatts lend you their Flash Camera: tap it for snapshots and merge them up to a golden frame. Six weekly events now take turns.
- NEW SEASONAL EVENT: MISS GALAXY PAGEANT (opens May 15), two weeks at the pageant with its own board and energy (applause). A sash press and a spotlight stage (8 levels each), Sashes and Crowns chains (10 tiers each), 12 tasks with the contestants and the cast, and a tiara for SAL.
- KEEPSAKE MACHINE RANK 6: the Spotlight. Merge two rank-5 keepsake machines to reach it.

### 0.2.19 - 2026-12-16

- NEW WEEKLY EVENT: SAUCER SWAP MEET with Glib's cousins from Ninefold. Their Trade Saucer hovers and beams up trade chips: merge trade tokens up to a Ninefold treasure. Five weekly events now take turns.
- NEW SEASONAL EVENT: HYDROPONIC BLOOM (opens Apr 1), two weeks in the greenhouse with its own board and energy (water drops). A grow tank and a sprinkler cart (8 levels each), Flowers and Veg chains (10 tiers each), 12 tasks with the cast, and a flower pot for SAL's head.
- ONE KEEPSAKE MACHINE: no more one-off bonus machines. Every seasonal event now gives a rank-1 copy of the Keepsake Machine; merge copies to rank it up (badge press, cocoa fountain, disco ball, love-o-meter, greenhouse). Higher ranks bank more and give better rewards. Any old bonus machines you have become rank-1 copies.

### 0.2.18 - 2026-12-16

- NEW WEEKLY EVENT: ROBOT RODEO with Sparks. His Wind-up Corral sends tin robots trotting: merge wind-ups from a key up to a golden bronco bot, cash them in, climb the prize track. Four weekly events now take turns.
- NEW SEASONAL EVENT: SWEETHEART SATELLITE (opens Feb 7), two weeks in the Love Shack with its own board and energy (hearts). A card press and a chocolate pot (8 levels each), Valentines and Chocolates chains (10 tiers each), 12 tasks with the cast, a 30-step track, and two keepsakes: a bow tie for SAL and a Love-o-meter for your main board.
- SAL wears his newest neck piece as well as his newest hat.

### 0.2.17 - 2026-12-16

- NEW WEEKLY EVENT: DRIVE-IN MOVIE NIGHT with Slick. His Popcorn Cart pops film reels: merge them from a film strip up to a golden premiere ticket, cash them in, climb the prize track. Three weekly events now take turns.
- NEW SEASONAL EVENT: NEON NEW YEAR (opens Dec 28), two weeks at the party with its own board and energy (confetti). A firework rack and a jukebox (8 levels each), Fireworks and Party chains (10 tiers each), 12 tasks with the cast, a 30-step track, and two keepsakes: a party hat for SAL and a Disco Ball for your main board.
- Events finished before 0.2.16 now wrap up: a finished weekly event's machine rolls away, a finished season asks END EVENT or PLAY ENDLESS, finished events no longer offer a bet, and a bet placed on an already finished track is refunded.
- SAL wears his newest hat.
- The shop's SAL has room for his hats.

### 0.2.16 - 2026-12-16

- Hourglasses speed up crates too: drop one on a crate to start it unpacking and take its time off the wait. Whatever the crate doesn't need stays in the hourglass.

### 0.2.16 - 2026-12-16

- Hourglasses speed up crates too: drop one on a crate to start it unpacking and take its time off the wait. Whatever the crate doesn't need stays in the hourglass.
- When a weekly event's last prize is claimed, its machine rolls away and leftover tokens turn into coins.
- When a seasonal event's whole track is done, you choose: END EVENT now, or PLAY ENDLESS for rewards every 80 points (coins and energy, sometimes gems or XP; no more machines).
- The event banner shows the right season after a switch.

### 0.2.15 - 2026-12-16

- HOURGLASSES: any two merge into one holding their total time. Drag it onto a machine to fill that machine to the brim; whatever is left stays in the hourglass. Merged hourglasses get their own time-bank look. Prize hourglasses are smaller to match the 1-minute charges.
- NEW TOOLS: the ATOMIC BOOSTER lifts an item one tier, the ATOM SPLITTER splits an item into two of the tier below. Find them in crates or buy them in the shop.
- Every machine type has its own coloured halo: drinks blue, food green, weapons red, gear orange, rides yellow, robots purple, events gold. Their items glow softly in the same colour.
- Machines make 4 times as much per charge set.
- EVENT BETS: the first time you open an event, bet 100, 250 or 500 gems (or not). Finish every reward tier and win 5 times your bet.
- Every event has enough tasks and orders to finish its whole reward track: seasonal events keep handing out bonus tasks until the last tier.
- Side trips can be called home early with gems, cheaper the closer they are to coming back.
- Animations no longer all peak at the same moment.

### 0.2.14 - 2026-12-15

- NEW WEEKLY EVENT: METEOR SHOWER NIGHT with Dr. Volta. Her Star Scope catches stardust: merge it from a star speck up to a comet, cash it in, climb the prize track. Weekly events now take turns.
- NEW SEASONAL EVENT: FROST PLANET HOLIDAY, two weeks in the holiday workshop with its own board and energy (cocoa cups). A gift wrapper and a snow cannon (8 levels each), Gifts and Snow chains (10 tiers each), 12 holiday tasks with the cast, a 30-step track, and two keepsakes: a frost scarf for SAL and a Cocoa Fountain for your main board.
- Seasonal events open on their own dates through the year. Keepsakes stay forever, and SAL wears all of them.
- The event banner's count and bar update as you cash in tokens (it froze before).
- Long countdowns read in days and hours.
- SAL's scout hat sits properly on his head.
- The X2 battery pulses instead of spinning.
- Cheats: collapsible sections, and every item, bonus, machine and event piece can be spawned.

### 0.2.13 - 2026-12-15

- The Jamboree campfire burns with real, flickering fire: on the board, the banner, the camp page and in the Library.
- SAL's keepsake scout hat is a proper 3D campaign hat.
- The cheat menu has event cheats: start the sale, stamps, next sale prize, catcher, start or enter the Jamboree, badges, camp points, scout tasks, camp machines, keepsakes, rush orders and the reward spot. Stamps can be spawned too.

### 0.2.12 - 2026-12-15

- Storage grows with every slot you buy.
- Organize storage: drag items to rearrange, or sort by NAME, TYPE or RARITY, ascending or descending. A tap still puts an item back on the board.

### 0.2.11 - 2026-12-15

- The Library has an EVENTS tab: the Static Sale (catcher, stamps) and the Solar Scout Jamboree (cookies, camping gear, cookie oven, campfire, badge press), each with its status and the same gem rewards for every find.
- The i on an event item opens its event page.
- Messages no longer slip out of their box.

### 0.2.11 - 2026-12-15

- The Library has an EVENTS tab: the Static Sale (catcher, stamps) and the Solar Scout Jamboree (cookies, camping gear, cookie oven, campfire, badge press), each with its status and the same gem rewards for every find.
- The i on an event item opens its event page.
- SAL wearing his scout hat no longer shows up as a grey box.
- Messages no longer slip out of their box.

### 0.2.10 - 2026-12-15

- Machines recharge a set of charges every 60 seconds at every level. Event machines keep their 10 minutes.
- Double bubbles have a DECLINE button (in the item panel and the bubble pop-up). Declined or timed-out bubbles turn into one coin on the board.
- Double bubbles turn up a little more often.

### 0.2.9 - 2026-12-15

- Energy over the cap was never lost, but it looked like it: the bar now turns orange and shows how much extra you hold.
- Library gem tags on the tabs are no longer cut off at the top.
- The energy tip box fits all its text.

### 0.2.8 - 2026-12-15

- The game fills the whole screen: no more black bars, and the splash screen is full height.
- New main menu with Play, Options and Discord, starring SAL and the cast.
- Tap once to select an item and see everything about it; tap it again to use it.
- Bigger item panel with what the item is, what it merges into and its buttons. Bigger dock icons.
- Machines bank charge sets: higher levels store more, so coming back after a while means real stock to tap.
- The reward spot (bottom left): level-up gifts, event prizes, trip finds and shop buys wait there. Tap it to place the next one, or drag it onto a square.
- The boost button is now the battery: X1 normal, X2 spinning, X4 crackling with lightning.
- Energy refill time sits inside the energy bar. Coin and gem counters grow with the number.
- Drag items straight onto Storage.
- Merge bonuses spring out of the merge and land in their square.
- The Static Sale gets a proper banner with the SALE! starburst, and asks you to accept it first; the catcher goes to the reward spot.
- The order strip scrolls sideways and shows every mission type on its card: Story, Order, Sale Order, Daily, Trip and the new RUSH orders (30 minutes, big tips in coins and gems).
- Order cards keep the same size however many there are.
- Shop: daily stock can be bought with coins or gems. Energy refills come in coins and gems, 5 of each per day. A supply crate for coins and a big crate for gems.
- Crates can be opened at once with gems; cobwebs can be cut free with gems. A crate keeps its timer when you move it.
- Library: it scrolls, the i button opens it right at that item, there is a Bonuses tab, every find pays gems and a finished chain pays 25. Machines animate in their own tiles.
- Every Missions tab has an i button. Tap any icon on a reward screen to see what it is.
- Messages are centred and styled. Discord link in Settings. Lower-case i buttons.

### 0.2.7 - 2026-12-07

- The Library only shows items you have made yourself, by merging or from a machine. Cobwebbed stock no longer counts.

### 0.2.6 - 2026-12-07

- SAL walks you through the shop when you start. Replay it any time from Settings.
- Orders show green check marks on the items you already have, on the card and on the board. A ready order says TAP TO TURN IN.
- The dock works like tabs: switch between Missions, Storage, Shop, Library and Perks without closing. X closes.
- Bigger, centered dock buttons, with a count of everything ready to turn in.
- Missions has Story, Orders, Dailies and Trips tabs: every customer order, three dailies a day, and side trips with a real success chance.
- Tap energy, coins or gems to see what they do and when energy refills.
- The Library is bigger and adds Machines (every machine, animated) and Characters (the whole cast, unlocked as you meet them).
- Starting stock now counts as found in the Library.

### 0.2.5 - 2026-12-07

- The whole cast is drawn: every story character with moods, the regulars and all 40 daily customers.
- Regulars now drop by as customers.

### 0.2.4 - 2026-12-07

- The order cards at the top no longer flicker or disappear when you tap the board.

### 0.2.3 - 2026-12-07

- Fixes the SideStore install check (the app's permission notes were blank).

### 0.2.2 - 2026-12-07

- New app icon and launch screen.

### 0.2.1 - 2026-12-07

- Settings polish.

### 0.2.0 - 2026-12-07

- First iPhone beta.
- Merge two of the same item into something better, run the 7x9 board, fill customer orders and the story missions.
- Six animated machines: Soda fountain, Diner grill, Armory bench, Suit press, Rocket garage, Robot lab.
- Weekly event: the Static Sale. Seasonal event: the Solar Scout Jamboree, with its own camp board.
- Cloud save: play on your phone and your PC with one save (Settings > Cloud save, email + code, no password).
