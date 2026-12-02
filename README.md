# Better Filters

A World of Warcraft (Retail) addon that gives the **Premade Groups** dungeon and raid pages their own movable window, with clean, flat filter panels built into it. There are panels for finding **Dungeon** and **Raid** groups, separate panels for filtering the **applicants to your own listing**, and a **Group Overview** that regroups your party, your raid, or the members of any listing by item level, class, tier set, raid buff, raid progress, Mythic+ keys or parses. It also adds instant sign-up and role buttons, sorting, per-player notes you can share, spec icons, a keystone button, and a minimap button.

> Interface version: `120107` (patch 12.1.7) · Addon version: `2.1.0` · Saved variables: `BetterFiltersDB`

---

## Table of contents

- [What is new in 2.1.0](#what-is-new-in-210)
- [Features at a glance](#features-at-a-glance)
- [Installation](#installation)
- [The window](#the-window)
- [How the filters work](#how-the-filters-work)
- [Dungeons panel](#dungeons-panel)
- [Raids panel](#raids-panel)
- [Sorting](#sorting)
- [Signing up](#signing-up)
- [Applicant filters (your own listing)](#applicant-filters-your-own-listing)
- [Group Overview](#group-overview)
- [Listing members](#listing-members)
- [Notes](#notes)
- [Applied-group display](#applied-group-display)
- [Minimap button and commands](#minimap-button-and-commands)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)
- [Project layout](#project-layout)
- [Contributing](#contributing)

---

## What is new in 2.1.0

Version 2.1.0 is built for **patch 12.1.7**.

- **Instant sign up works again.** 12.1.7 stopped addons from confirming a sign-up the old way, which broke instant sign up. It is rebuilt: moving the mouse over a listing now **selects it**, so one click signs you up. If the game ever refuses the automatic press, the sign-up window opens with its Sign Up button under your mouse instead, so one more click finishes it.
- **No sign-up note.** The game now clears the optional note and no longer lets addons write it or copy it for you, so instant sign up sends none, and the note box in the filter panels is gone. To send a note, turn Instant sign up off and use Blizzard's own sign-up window.
- **"Building Data" progress bar.** While the Group Overview is still collecting what a view needs, the list is dimmed and a bar shows how far along it is, instead of lines filling in one by one.
- **Raid picker fix.** The raid list on the Progress view opens above the player lines, so every raid can be picked.
- Everything from the earlier 1.x window work is still there: the Better Filters window, member panels for any listing, realm guessing, links, the applicant preview and the group overview next to your applicants.

---

## Features at a glance

**Everywhere in Premade Groups**
- Dungeons and Raids open in their own **movable Better Filters window** with a flat, dark look and our filter panel as its right-hand column. The game's Group Finder window is left exactly as it is.
- **Filter enabled** master switch, and a panel that only shows in the matching Group Finder category.
- **Instant sign up**: hover a listing to select it and click to sign up straight away, with no note (hold Shift, Ctrl or Alt to only select it). On by default, can be switched off.
- **Playstyle** filter (Learning, Relaxed, Competitive, Carry Offered) with three states per button.
- **Sort** dropdown for dungeon and raid listings.
- **Sign-up role buttons** in the sign-up dialog.
- **Notes**: right-click a group or player to add a good or bad note, with chat alerts when noted players join your group, and a button to **share your notes** with your group.
- **Applicant filters** for your own listing, with a separate panel for dungeons and for raids.
- **Group Overview** for your group, for your own group next to your applicants, and for the members of **any listing** (a small button on every row).
- **Browse Groups** and **Back to Group** buttons, also for non-leaders in a queued group.
- **Minimap button** that opens the Group Overview, compatible with minimap button bars such as Bazooka and Ellesmere UI.
- Works next to **Raider.IO**: its side panel and tooltips sit to the right of ours.

**Dungeons**
- Leader Mythic+ score range slider, and the leader's M+ score shown on every listing.
- Key level range slider.
- Group composition: Has Tank, Has Healer, Has Bloodlust class, and **Fit my party**.
- Quick dungeon buttons, sorted alphabetically with readable abbreviations.
- **Spec icons** in place of Blizzard's class-coloured role icons.
- **Role Filled**: a listing you applied to turns orange when its group has what it needs for your role.
- **Keystone button**: shows your key and opens the listing page for it.

**Raids**
- Difficulty buttons (Normal, Heroic, Mythic).
- Range sliders for the number of tanks, healers and DPS in a group.
- Raid tabs with abbreviations and artwork; selecting a raid filters to it.
- Per-boss filters: still alive or already killed.
- Role counts shown on raid listings you have applied to.
- On raid listings: how many players of **your class** and of **your tier token group** are in the group.

---

## Installation

1. Download this repository (green **Code** button, then **Download ZIP**) or clone it.
2. Make sure the folder is named exactly **`BetterFilters`** and contains `BetterFilters.toc`, `BetterFilters.lua` and `icon.tga`.
3. Copy the folder to your AddOns directory:
   - Windows: `C:\Program Files (x86)\World of Warcraft\_retail_\Interface\AddOns\`
   - macOS: `/Applications/World of Warcraft/_retail_/Interface/AddOns/`
4. Start the game, or type `/reload` if it is already running.
5. Make sure **Better Filters** is ticked in the AddOns list on the character-select screen.
6. Open the Group Finder (default key `I`), go to **Premade Groups**, pick **Dungeons** or **Raids**, and the Better Filters window opens.

If the game says the addon is out of date, tick **Load out of date AddOns** on the AddOns screen.

---

## The window

The game's own Group Finder window (Dungeon Finder, Raid Finder, Premade Groups) is untouched. When you pick **Dungeons** or **Raids** in **Premade Groups** and look for a group, the game's window closes and the Premade Groups page opens in a **Better Filters window** instead.

**What the window is**
- **Movable**: drag it by its title bar. It remembers where you left it and grows to the right and downwards when panels open, so the part you are pointing at stays under your mouse.
- **Flat style**: buttons, the search box and the background use the same flat dark look as the filter panels. Our filter panel is docked as its right-hand column.
- **Sized to the page**: wide for the lists of groups, narrower for the applicants to your own listing. It gets wider again when the member panel is open (see [Listing members](#listing-members)).

**When it opens and closes**
- It opens when you start looking for a Dungeon or Raid group, and when you list one (when you press **List Group**). Setting up a listing (the **Start a Group** form) stays in the game's own window until it is listed.
- **Back** (bottom left) returns to the game's window on the category page.
- The **X** or **Escape** just closes ours.
- The **Group Finder key** while ours is open closes it. The next time you open the Group Finder, you come back to it: onto your applicants when you have a group listed (also right after a `/reload`), and onto the list of groups you were browsing if you closed it there. Pressing **Back** forgets the list, so the next open gives the game's window.
- Choosing **Start a Group** from inside our window hands you back to the game's window for the form.

**The bottom buttons**
- On your applicants page, **Browse Groups**, **Delist** and **Edit** share the width evenly at one height.

---

## How the filters work

Most buttons cycle through **three states** with each click:

| Click | State | Colour | Meaning |
| --- | --- | --- | --- |
| Start | Empty | Grey | No preference |
| 1st | Include | Green | Group **must** match |
| 2nd | Exclude | Red | Group **must not** match |
| 3rd | Back to empty | Grey | No preference |

This applies to Playstyle, Has Tank / Has Healer / Bloodlust, and the dungeon buttons. Boss buttons use the same cycle with their own meaning (see [Raids panel](#raids-panel)).

Filters apply on top of whatever search Blizzard's own box has returned. Changing a filter refreshes the list immediately, and the result count updates accordingly.

---

## Dungeons panel

### Top section
- **Filter enabled**: turns all filtering on or off without losing your settings.
- **Notes**: opens the notes list (the button turns green while that list is open). See [Notes](#notes).
- **Sort**: orders the listings, see [Sorting](#sorting).
- **Instant sign up**: see [Signing up](#signing-up).
- **Sign-up role buttons**: see [Signing up](#signing-up).

### Playstyle
Buttons for each playstyle the game uses. Excluded playstyles read "No ...".

| Blizzard label | Name used by the game's data |
| --- | --- |
| Learning | Learning |
| Fun (Relaxed) | Relaxed |
| Fun (Serious) | Competitive |
| Expert | Carry Offered |

### Group composition
Tri-state buttons, plus one switch:
- **Tank**: require or exclude a tank in the group.
- **Healer**: require or exclude a healer.
- **Bloodlust**: require or exclude at least one class that can provide Bloodlust or Heroism.
- **Fit my party**: reads your current group and hides groups that already have the roles you bring. A tank in your party hides groups with a tank, and so on for healers and DPS.

### Sliders
- **Leader score**: two handles set a minimum and maximum Mythic+ rating for the group leader. Leave the bottom handle at the bottom for "no lower limit" and the top handle at the top for "no upper limit".
- **Key level**: the same two-handle slider for key level. The panel also shows the matching range text so it can be used with Blizzard's own search syntax.

### Dungeon buttons
- One button per dungeon, sorted alphabetically.
- Abbreviations are the first letter of each word (for example *Den of Nalorak* is DON), with hand-set overrides for a few names such as Void Scar Arena (VSA).
- Same three-state cycle: include, exclude, reset.

### On the listings
- **Leader score**: the group leader's Mythic+ score is shown on each listing, to the left of the group's composition, coloured by rating.
- **Spec icons**: each member's **spec icon** instead of the class-coloured tank/healer/DPS icons, ordered tanks, healers, then DPS, with small grey dots for open slots. If the game does not expose a member's class or spec, that listing keeps Blizzard's default icons.
- **Role Filled**: once you have applied, the row turns orange with "Role Filled" in the middle when the group already has what it needs for your role (1 tank, 1 healer, 3 DPS). Raid listings do not do this.

### Keystone button
The button at the bottom of the panel shows the keystone your character holds, for example `+12 BV`, using the same short dungeon names as the dungeon icons. Click it to open the Group Finder on the Dungeons **Start a Group** page. You then pick the dungeon, a playstyle and a title and press **List Group** yourself.

> The game does not let addons fill in a listing title or press List Group, so a one-click listing is not possible.

---

## Raids panel

The raid panel keeps **Filter enabled**, **Notes**, **Instant sign up** and **Playstyle** from the dungeon panel, has its own **Sort** dropdown (left of Instant sign up), and adds:

### Difficulty
Normal, Heroic and Mythic buttons with the same three-state cycle.

### Group role counts
Three range sliders set the minimum and maximum number of **tanks**, **healers** and **DPS** in a group.

### Raid tabs and bosses
- A tab per raid in the current tier that the Group Finder lists, shown with an abbreviation and the raid's artwork. Click a tab to show only that raid, click it again to show all raids.
- With a raid selected, each of its bosses gets a button:
  - first click: **green**, the boss is still alive (group has not killed it)
  - second click: **red**, the boss is already killed
  - third click: reset
- **Clear** resets all boss filters.

Boss names and the raid list come from the in-game Encounter Journal, so they update with the game.

### Class and tier counts on listings
Under the tank/healer/DPS numbers of a raid listing, two counts show how many players in that raid share **your class** and **your tier set token group** (Woven, Cured, Cast or Forged, by armour type).

---

## Sorting

Both listing panels have a small **Sort** dropdown (the open list has a clear outline). It reorders the groups the search returned and works together with the filters.

| Option | Dungeons | Raids |
| --- | --- | --- |
| **Default** | Blizzard's order | Blizzard's order |
| **Leader M+ score** | Highest leader score first | n/a |
| **Missing members** | Groups that are closest to full first | n/a |
| **Same class as you** | n/a | Groups with the most players of your class first |
| **Tier token count** | n/a | Groups with the most players on your tier token first |

The choice is saved separately for dungeons and for raids.

---

## Signing up

### Instant sign up
With **Instant sign up** on, moving the mouse over a listing selects it, and clicking it signs you up straight away, using the role you set. No note is sent. Hold Shift, Ctrl or Alt while clicking to only select the listing instead.

Listings you have already applied to are left alone when you hover them. Since 12.1.7 the game can refuse an addon's automatic confirm; if that happens, the sign-up window opens with its **Sign Up** button under your mouse, and one more click signs you up.

### Sign-up note
The game now clears the optional note each time the sign-up window opens, and does not let addons write into it or copy to your clipboard for you. Instant sign up therefore sends no note. To send one, turn **Instant sign up** off and use Blizzard's own sign-up window.

### Role buttons
In Blizzard's sign-up dialog, under the optional note, there are role buttons for the roles your class can play: three for a class with all three roles, two for a class with two, and none for a class with only one. Pick the role you are signing up as. Your choice is remembered for each class.

### Your role on applied rows
Once you have applied, a small tank, healer or DPS icon sits to the left of the sign-up timer, on the same line as the timer and the cancel button, so you can see which role you applied as.

---

## Applicant filters (your own listing)

When you list your own group, the Better Filters window opens on your applicants, with a **Better Filters** panel as its right-hand column (the dungeon version for dungeon listings, the raid version for raid listings). It hides applicants who do not match; **nobody is declined**, and hidden applicants come back when you loosen a filter. A "Showing X / Y" counter shows how many are visible. Dungeon and raid filters are saved separately.

A full-width **Group Overview** button sits under the counter. It is green while the Group Overview is open.

How groups of applicants are treated: a party that applies together is **hidden if any member matches something you exclude**, and **shown if any member matches something you include**.

### Your group next to your applicants
As soon as someone is in your group, the **Group Overview** opens inside the window, next to your applicants: the **M+** view for a dungeon listing, the **Progress** view for a raid listing (you can switch views). It goes away when you are alone again.

**Hover an applicant** (or one of the players applying together) and, after a brief moment, a **gold-tinted line** appears in the overview where that player would land in your group, for whichever view is open. These preview lines do not change any counts or averages. On the **Raid Buff** view, a buff nobody in your group brings but the applicant does comes off the "Missing" list and is shown in gold as "The applicant brings ...".

The applicant tooltip, and Raider.IO's panel, sit to the right of our panels, so nothing covers them.

### Browse Groups and Back to Group
- **Browse Groups** takes you to the list of groups. It shows for every member of a queued group, not just the leader, and the list stays put when the applicant page refreshes.
- Press **Back** in the list and you return to the category page; press **Back to Group** (it replaces *Start a Group* while you have a listing) to come back to your applicants.

### Dungeon listings
| Filter | What it does |
| --- | --- |
| Filter enabled | Master switch for this panel. |
| Role | Tank / Healer / DPS buttons, with the usual include / exclude cycle. |
| Fit my group | Only shows applicants for the roles your group is missing (1 tank, 1 healer, 3 DPS counted from your current group, you included). Updates when your group changes. |
| Item level | Two-handle slider, 250 to 350. Bottom means no lower limit, top means no upper limit. |
| Dungeon rating | Two-handle slider on the applicant's overall Mythic+ rating, 0 to 4200. |
| Bloodlust class | Only bloodlust classes (green) or none of them (red). |
| Hide bad notes | Hides applicants you have a bad note on. |
| Only good notes | Only shows applicants you have a good note on. |
| Class | One icon per class, four per row, with include (gold ring) / exclude (red ring and cross) / reset. **Clear** resets them. |

### Raid listings
The same panel without Fit my group and Dungeon rating, plus a **Missing buffs** button on the Class row:
- **Missing buffs** clears the class filters, then selects every class that brings a raid buff nobody in your group (you included) brings yet.
- The **cogwheel** next to it opens a popup where you choose which raid buffs you care about. All are selected by default; the choice is saved.

| Class | Buff |
| --- | --- |
| Mage | Arcane Intellect |
| Warrior | Battle Shout |
| Priest | Power Word: Fortitude |
| Druid | Mark of the Wild |
| Shaman | Skyfury |
| Evoker | Blessing of the Bronze |
| Monk | Mystic Touch |
| Demon Hunter | Chaos Brand |
| Hunter | Hunter's Mark |
| Paladin | Devotion Aura |
| Rogue | Atrophic Poison |
| Warlock | Curses / Gates |

The list lives in `RAID_BUFFS` in `BetterFilters.lua` if the game changes it.

---

## Group Overview

A panel that regroups **your party or raid**. Open it with the **Group Overview** button in the applicant panels, with the **minimap button**, or with `/bf g`. Drag it by its background to move it; it can be closed with the **x** or Escape.

- **Cogwheel** (top right, next to the x): makes the whole panel 30% bigger, or back to normal. It grows from the cogwheel, so the button stays under your mouse.
- **Recently Left** (checkbox, top left): keeps players who left your group in the list, marked in red with "Left". Click a "Left" line to clear it.

Views are picked with the buttons at the top; the ones that apply to your situation are shown, spread over the panel's width:

| View | What it shows |
| --- | --- |
| **Ilvl** | A bold line with the average item level of the group, then Tanks, Healers and DPS, each with its own average and each player's spec and item level. |
| **Class** | Players grouped by class, in class colours. |
| **Tier Set** | Players grouped by tier token (Woven, Cured, Cast, Forged), with the classes of each token. |
| **Raid Buff** | Players grouped by the raid buff their class brings, with a line at the bottom naming the buffs nobody brings. |
| **Progress** | In a raid: players grouped by their raid progress, see below. |
| **M+** | In a party, or alone: each player's best key in every dungeon of the season, see below. Exclusive with Progress. |
| **Parses** | With Archon Tooltip installed: players grouped by their warcraft-logs parse, see below. |

Every player line shows their role icon, name in class colour, spec and item level. **Click a name to inspect that player** on the Ilvl, Class, Tier Set and Raid Buff views. Item levels and specs of players you have not inspected are read in the background, one at a time, when they are in range.

**Building Data**: while a view is still collecting what it needs (item levels and specs on the Role tab, achievements on Progress, realms for a listing's members), the list is dimmed and a small bar with "Building Data" above it shows how far along it is. It disappears when the data is ready, or after 12 seconds without any change (for a player out of range, say).

### Progress view
Pick a raid from the dropdown at the top; your choice is remembered. Players are grouped from best to worst:

1. **Cutting Edge**
2. **Mythic X/N** (by number of Mythic bosses killed)
3. **Ahead of the Curve**
4. **Heroic X/N**
5. **Normal X/N**
6. **No progress**
7. **No Raider.IO data**

Each line shows a coloured summary such as `M 3/8  H 8/8  N 8/8` and an **AotC** or **CE** tag. **Hover a line for a boss-by-boss list** with the kill count on each difficulty.

- The raid list, difficulties and kills per boss come from **Raider.IO**, so the Raider.IO addon must be installed.
- **Ahead of the Curve** and **Cutting Edge** are read from the game's own achievements, only for players in range, and the tag appears once a player has been read. Achievements are matched by name, so this works with an English game client.
- The first time you use the Progress view, the addon looks up the raid achievements in the background. This takes a few seconds, does not freeze the game, and is kept until the game updates.

### M+ view
A grid with one line per player and one column per season dungeon, headed by the same short names as the dungeon filters (AOF and so on). Each cell is the player's best key in that dungeon: **timed keys are coloured by level** like the main table, untimed ones are grey, and a dash means no key.
- Columns are shaded in alternating tones, and **hovering a column header lights up the whole column** and names the dungeon.
- **Hover a cell's line** for a coloured tooltip with the player's runs.
- Keys come from the game for people in your group, and from Raider.IO when the game has nothing (for example someone who just joined).
- Players are grouped by their season score, and each group shows its average.

### Parses view
Needs the **Archon Tooltip** addon. Players are grouped by their average parse bracket (colour-coded like on the logs site), with their score on the line and the difficulty and progress they were parsed at. Players with no parses are grouped as such. **Hover a line** for more detail.

### Links
On the **Progress**, **M+** and **Parses** views, **click a line** to get a link to that player. A small box opens with the link already selected: press **Ctrl+C**, then Escape (addons cannot write to your clipboard directly).
- **Progress** and **M+**: the player's page on **Raider.IO**.
- **Parses**: the player's page on **Warcraft Logs**.
- When the player's realm is not certain (a guessed realm, below, or an unusual realm name), you get a **search** link for that name instead of a profile link.

---

## Listing members

Every dungeon and raid listing in our window has a slim **`>`** button at the right edge of its row (the row's other icons and counts move left to make room). Click it and the **Group Overview for that listing's members** opens between the list and our filter panel. The row gets a **gold outline**, and the button turns into **`<`**.

- Only one listing is open at a time: click `>` on another row to swap, or `<` on the open one to collapse. The window grows to the right so the button stays under your mouse.
- The panel fills the window's height and gets a slim scroll bar when it is longer.
- It uses the same views as the Group Overview: **Role** (instead of Ilvl, since a listing does not tell us item levels), **Class**, **Tier Set**, **Raid Buff** (what that group is missing), **Progress** for raid listings, **M+** for dungeon listings, and **Parses** with Archon Tooltip. Click a line on Progress, M+ or Parses for the [link](#links).
- It works from what the game shows in the listing: each member's name, class, spec and role. Raider.IO and Archon are looked up by name.

### Which realm?
The game does not tell us the realm of a listing member (except the leader's). So, for Progress, M+ and Parses:
1. **Your own realm and its connected realms** are tried first. This resolves most players.
2. If that finds nothing, in **Europe** the addon **guesses**: it tries a built-in list of European realms, checks the class against Archon Tooltip's data where Archon knows the player, and only accepts the result when **exactly one realm fits** (otherwise it shows nothing rather than guess wrong).
3. A guessed player's line gets a faint **orange tint** and a **"Guessing Realm"** tooltip, and links to them are search links.

A few names are resolved at a time, so the game does not freeze; the **Building Data** bar shows how far along it is. The guess is only done in Europe, and the realm list may miss some realms.

---

## Notes

Attach a short note to any player, or to a group leader, from the Group Finder.

- **Add a note**: right-click a group listing (the note attaches to its leader) or a player in a group, then choose the add-note entry.
- **Good or bad**: notes are Good (green) or Bad (red), each with free text.
- **Tooltips**: hovering a listing or player shows the note on one line, coloured by type.
- **Notes panel**: the **Notes** button opens a free-floating, movable list of every stored note where you can review and delete them. A toggle at the top of the panel enables or disables chat alerts.
- **Chat alerts**: when a player you have a note on joins your group, a chat message shows their name and note. Alerts fire for both good and bad notes.

### Sharing notes
A **share icon** at the top left of the Notes panel (opposite the X) sends your notes to the members of your group. Each of them gets a prompt, and if they accept, the notes are added to their list.
- **Nothing is overwritten**: a note someone receives never replaces a note they already have on that player; players they already have noted are skipped.
- Your notes are only sent to people in your group, and only when you press the button.

Notes are stored per `Name-Realm`, so the same player is matched wherever you meet them.

---

## Applied-group display

When you have applied to a group, Blizzard hides the group's composition and shows a pending label, timer and cancel button. Better Filters keeps the comp visible:

- **Dungeons**: the spec icons stay on the row, on the playstyle line, ending at the cancel button. The word "Pending" is hidden; the timer and cancel button are raised slightly.
- **Raids**: the role counts (tank, healer, DPS) are shown on the playstyle line in the same position, with the timer and cancel button raised the same way.
- **Your role**: the icon of the role you applied as sits next to the timer (see [Signing up](#signing-up)).

Because the game may stop exposing member data once you apply, the addon remembers a group's comp from the last time it drew that row **before** you applied and shows that. If you applied before the row was drawn, Blizzard's default display is used.

---

## Minimap button and commands

- **Minimap button**: a small Better Filters button on the edge of the minimap. **Left-click** opens or closes the Group Overview. **Drag it** to move it around the minimap; it remembers where you put it.
- It registers as a data broker launcher and with the standard minimap-button library, so **minimap button bars** (Bazooka and similar) and UI suites such as **Ellesmere UI** can pick it up and manage it. When one of those takes it over, it follows their rules.
- **`/bf g`**: opens or closes the Group Overview from the chat box.

---

## Limitations

These come from restrictions Blizzard places on addons, not choices in this addon:

- **No keyword filter.** Group titles and descriptions are protected values that addons cannot read, so filtering by text in the listing title is not possible.
- **No group-leader item level.** The game does not expose item levels in the search results, which is also why the listing-members view has no item levels.
- **No one-click listing.** An addon cannot type a listing title or press List Group, so the keystone button only opens the listing page.
- **Hidden applicants are not declined.** Declining and inviting need a real click from you.
- **Instant sign up cannot send a note.** The game clears the note and blocks addons from writing it or confirming the sign-up for them, so one click signs you up without one.
- **The Blizzard search box cannot be filled by an addon.** Writing to it is blocked as a protected action, and so is the clipboard: links open in a box for you to copy.
- **Realms of listing members are not given.** Connected realms work well; for other realms the addon can only guess in Europe, and shows nothing when it is not sure.
- **Some data can be hidden by the game** in certain situations (for example in a Mythic+ run or an encounter). Where that happens the addon leaves Blizzard's own display alone rather than guessing.
- **Game patches can move things.** The window layout and the positions of the timer, cancel button, role icons and the expand buttons on rows depend on Blizzard's frames and may need adjusting after a patch.

---

## Troubleshooting

- **Panel does not appear**: check the addon is enabled, then `/reload`. The window only opens for the Dungeons and Raids categories of Premade Groups.
- **A Lua error appears**: install a Lua error display such as BugSack/BugGrabber, or enable `/console scriptErrors 1`, and include the message in your bug report.
- **The minimap button is blank**: make sure `icon.tga` is inside the `BetterFilters` folder, then restart the game.
- **Progress or M+ say there is no data**: install Raider.IO and make sure it is enabled. Players without a Raider.IO profile appear under "No Raider.IO data".
- **The Parses view is missing**: it needs Archon Tooltip.
- **No AotC or CE tags**: the player has to be in range for the achievements to be read, and the game client has to be in English.
- **Raider.IO's panel overlaps ours**: it is moved to the right of whichever Better Filters panel is showing; reload the UI if it was loaded after us.
- **A filter seems to have no effect**: check **Filter enabled** is on, and that the group list was refreshed after changing the setting.

---

## Project layout

```
BetterFilters/
├── BetterFilters.toc    # addon manifest (interface version, saved variables)
├── BetterFilters.lua    # the whole addon
├── icon.tga             # minimap button and addon list icon
├── logo.png             # logo for the project page
├── logo-128.png         # small logo
└── README.md
```

`BetterFilters.lua` is organised in sections: defaults, helpers, filtering logic (dungeons and raids), list refresh and instant sign-up hooks, sorting, the shared flat UI widgets, spec icons and listing decorations (leader score, role counts, Role Filled, the expand button), raid class and tier counts, notes and note sharing, the Group Overview (including the realm lookup and links), the dungeon and raid panels, sign-up roles, the keystone button, the applicant filter panels, Raider.IO support, the Better Filters window, and startup.

---

## Contributing

Issues and pull requests are welcome. When reporting a bug, please include:
- the game version and addon version,
- the exact Lua error text if there is one,
- a screenshot if it is a layout problem.

The addon is written in plain Lua with no external libraries of its own (it only uses the minimap-button libraries if another addon provides them), so there is no build step: edit `BetterFilters.lua`, `/reload` in game and test.

---

## License

GPL-3.0 license