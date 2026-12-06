# Flag-War - Game Rules (source of truth)

All in-game text is **English only**. The profanity filter covers English only.

## 1. Constants

| Item | Value |
| --- | --- |
| Round length | Not fixed: runs until the last flag is left. Dynamics should produce about 80 s |
| Max players per round | 100 |
| Gap in the circle | 10% of the circumference, rotates around the circle |
| Joining | Type the English country name in chat until the next round starts |
| Spelling | English country name, case-insensitive. Turkish-letter variants accepted (e.g. dotted/dotless i). **No short codes** (TR, US...) - they collide with normal chat words |
| Championship | Belongs to the **country**, not the nickname |
| Break between rounds | 10 s |
| Minimum players | 2. Otherwise the round is delayed 10 s |
| Overall ranking | Resets weekly, Monday 00:00 Istanbul time |
| Long round | After 120 s, every 10 s show the warning `WARNING: THE GAP IS GROWING` and grow the gap by about 10% of its initial size |
| Chat access | Subscribers only |

## 2. How to join

A chat message that matches a country name (case-insensitive, accepted variants) adds that viewer to the queue of the next round with that country's flag. The first 100 viewers in the queue play the next round (plus guaranteed Super Chat slots, see 7). Several viewers may play the same country: each gets their own flag object; the championship is still credited to a single country.

## 3. Arena rules

- Each player is a flag shown inside the circle: the nickname is drawn on top, the flag below it.
- Flags bounce off the circle edge and off each other.
- The circle has a gap of 10% of its circumference that rotates. A flag that leaves through the gap is eliminated. The last flag standing wins; its country gets the championship point.
- Nicknames with profanity or links are not shown. Nicknames in unrecognised alphabets are shown as `Player`.
- Flags that contain the shahada/takbir (Saudi Arabia, Iraq, Iran, Afghanistan and similar) are **not drawn**: show a plain circle in the country's main colour plus the English country name instead. The list of such countries and their colours lives in one data file.

### 3.1 Scene variety

One of four backgrounds per day (switches at 00:00 Istanbul time): Mon ice, Tue lava, Wed space, Thu arena, Fri ice, Sat lava, Sun space (Fri-Sun cycle still open). Safe zones: centre circle about 760 px at (960, 575) on a 1920x1080 canvas, top about 150 px for the ranking, bottom about 110 px for the strip. Background images are 1920x1080 PNG.

## 4. Championship

Top 5 countries are shown on the round-break screen. The ranking resets weekly.

## 5. Screen layout

- Top: ranking / champion list (small while a round is running).
- Centre: the circle.
- Bottom strip, always visible, English only: `TYPE YOUR COUNTRY IN THE CHAT · FIRST 100 PLAY NEXT`.
- Between rounds (10 s): champion countries list, the champion supporter (MVP) and their country, and the flags queued for the next round (updating live as chat keeps coming).

## 6. Example round

1. Viewers type country names during the previous round; the queue fills.
2. 10 s break screen shows the top 5 countries, the MVP, the queued flags.
3. Round starts; flags bounce; the gap rotates; flags leaving through the gap are out.
4. After 120 s the gap starts growing every 10 s with the warning.
5. Last flag wins; its country gets the point; back to 2.

## 7. Revenue and incentives (no pay-to-win: physics are never changed)

- **Gifts:** the gifter's flag glows, leaves a trail, and the nickname is drawn larger for that round. No physics change.
- **Super Chat:** a viewer whose Super Chat message contains a country name gets a guaranteed slot even when 100 is full. At most 20 of the 100 slots are guaranteed, assigned by arrival order.
- **Member badge:** members get a badge next to their nickname.
- **Weekly supporters list:** only the #1 supporter's nickname is shown (gold, larger), no amounts. Ranking by Super Chat totals, converted to USD at a single rate; resets Monday 00:00 Istanbul time.
- **MVP:** the top supporter of the winning country in that round is shown as "MVP" at the round end. Counts Super Chat totals only.
- **Country bar:** gifts fill the country's bar up to 10 USD (accumulates). When full, that country's flags get a gold frame / gold nickname in the next round. Visual only.
- No Super Sticker - only Super Chat and Gift. Gift API data availability must be verified.

## 8. Open points

- Source of the English profanity list.
- Test Super Chat behaviour in subscribers-only mode.
- "Subscribe" wording must not violate YouTube's reward-for-subscribe ban.
- List of neutral-look countries and their main colours.
- Fri-Sun scene cycle.
