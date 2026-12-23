# Changelog

Everything that ships in The Ledge is recorded here, newest first. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the version
numbers follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Each released version is one commit on `main`, tagged `vX.Y.Z`. Day-to-day work
happens on `develop`.

## [Unreleased]

## [0.14.0] - 2026-12-23

### Added

- **A Windows installer that looks like The Ledge.** It shows you what you are installing, on the app's own rings, card and island, ticks each step as it happens, and opens The Ledge with the introduction carrying on from there. It still installs for you only and needs no admin rights. For a silent install, use the release's `x64-update.exe` with `/S`.
- **Pause a demo.** The introduction's moving demos have a pause button.

### Fixed

- On a light Windows theme with The Ledge's theme on System, the numbers and logos on the strip were dark on its dark background. They are white again.
- The introduction's Cursor card showed Antigravity's plan and limits. Each card now shows its own.
- A session that went from working to idle in the same instant could keep showing as working until its next change.

## [0.13.0] - 2026-12-08

### Added

- **Click the island to keep it open.** A click pins the island's open view so you can read it without holding the pointer over it. Click it again and move away, and it closes.

### Changed

- **Everything moves on one ease-in, ease-out curve.** Cards, the Ledge's tab, menus, switches, sections opening, charts, pages and the introduction all start gently and settle the same way, and a card gliding between rings follows the same curve. Nothing bounces past its place any more.

### Fixed

- **The island opens and closes as one smooth move.** Its logo used to jump sideways as it opened, then the island grew upwards more slowly than its list faded in. Now the island grows, the list comes in and the logos and readings slide to their places together, and closing plays the same move backwards.
- **Pinning and unpinning cards is smooth.** The cards beside a newly pinned card slide over to make room, then it comes in from the strip the way every card does. Unpinning plays the same moves backwards, and a card pinned from its hover card glides into its place in the row. Before, cards jumped into place in one frame. The Control Centre's sidebar slides too when you turn a tool on or off.
- **Moving from one ring to the next no longer makes the card jump.** The card used to snap to the next tool's height in one frame and step between rings. Now it glides and grows or shrinks smoothly with its tail as the new tool's details fade in.
- **Cards no longer flicker sideways.** Pinning, unpinning, or a card growing could flash the cards a card's width out of place for a frame as their window resized. The window now holds still while cards are on show, and clicks pass through it everywhere except the cards.
- **Cards are drawn at their full size.** They were shown at 97 percent once they had appeared.
- **The Ledge's rings slide when a tool is turned on, off or reordered.** With the tab out, the other rings make room and the new one comes in, or the one turned off fades and the rest close up, and the tab grows or shrinks with them, gliding into place when only one ring is left or a second comes back. A pinned card glides to its new place beside them. Before, the whole tab faded to a new one, and the tab and the pinned cards could jump.

### Security

- **serde_json 1.0.157,** which fixes RUSTSEC-2026-0649 and RUSTSEC-2026-0650 in reading JSON (a reply nested deeply enough could overflow the stack).

## [0.12.2] - 2026-12-05

### Fixed

- **An update's download reads "42% done"**, written like every other percentage, without a space before the sign.

## [0.12.1] - 2026-12-05

### Added

- **Claude's prepaid balance.** Claude's card now shows what is left of the credits you bought, over what you bought ("Balance $10.74 / $20"), as Claude's own usage page does. It is read with the same login every five minutes, and only while usage credits are on.
- **OpenRouter shows what can stop a key.** A workspace or member budget gets its own bar when it is the one that would block the key first, with its own reset. The card also shows free-model requests left today and when the key expires. Amounts under a cent keep their size ("$0.004"), and the "Free tier"/"Paid" label is gone, since OpenRouter's docs define it two opposite ways.
- **Apify shows each of its caps.** Compute units, residential proxy, SERPs, data transfer and unblocker units each show what is left of their monthly cap once used, and memory and running jobs show while in use. Any of them can stop a run before the dollar limit does. The pace tick follows the account's own billing cycle.
- **Claude names Team and Enterprise plans**, and a reset that gives back one model's week is named for that model's limit on the card ("Fable resets" today), not always Fable.
- **Codex shows credits left** of a spend limit counted in credits, beside its share.
- **Ollama Cloud shows when its allowance resets**, the dollars left of it on current plans, and credits you bought. It reads Ollama's documented balance endpoint now, since the usage endpoint no longer carries limits.
- **GLM shows MCP calls left** this month beside its share, and its card links to Z.ai's subscription page.

### Changed

- **Updates and downloads have a new home**, [github.com/vikichand/the-ledge-releases](https://github.com/vikichand/the-ledge-releases), since The Ledge's code is private and its own page can't be opened. Versions before 0.12.1 look in the old place and find nothing, so install 0.12.1 once by hand; updates then arrive as before. The About page's links go there too.
- **A new licence.** The Ledge is free to download and use, under a short licence of its own in place of the Functional Source License. It can't be sold, shared or changed. The installer and the About page show the new terms.
- **Cards are quicker to read.** Usage credits read "$5.74 / $15" (left over the limit). Limit resets say how many are left ("1 left · use by 11 Dec"), never over how many there were; Codex's resets are headed "Resets" and read "0 usable · 1 held". Usage breakdowns are headed "By surface · this week" or "By model · 7 days", with no caption under them; the date the data is from shows only when it is not today's. Fable's line reads "6% of weekly, max 50%" and fits on one line. Codex and Antigravity show no credits row when the account has no credits, rather than "Credits 0". Screen readers still hear the long forms.

- **The open island is wider.** Open, it keeps room for three agent logos even when none is running, so its graphs have space; it grows to that width as it opens. Closed, it is as wide as what it shows.

### Fixed

- **A stopped Claude Code subagent no longer shows as working for days.** One that was stopped without ending never says it has finished; it now drops off the island once its log has been quiet for 30 minutes, as a quiet session does.
- **Cards say what the vendor sends, more exactly.** Apify's money row is named "Spend limit", since it shows what is left of the limit. DeepSeek leaves out an empty wallet beside one with money, and then shows its topped-up and granted split. OpenCode Go no longer shows a session reset that moves on every reading before the session has started. Antigravity and OpenCode Go say "Limit reached" when a limit is used up (OpenCode Go also when it reports itself rate limited). A balance a tool reports in another currency keeps that currency. Cursor's included usage reads in dollars ("$11.60 / $20"), not as bare numbers. Two explanation lines are shorter: "No limit" on a card with only an amount, and "Used after the limits above" under Codex's reserve model.
- **Every open Claude Code session is on the island.** A session left idle for more than a day used to drop off it while still open. Sessions now stay for as long as their Claude Code is running.
- **The strip no longer bulges as the Ledge opens.** It used to grow thicker under the pointer while it faded, which looked like a small jump just before the Ledge slid out. It now fades where it is.

## [0.12.0] - 2026-12-02

### Added

- **A week of outages in the diagnostics.** Overview, Reading health, with Developer mode on: the diagnostics now list each stretch in the last week when a tool could not be read, when it began and ended, and the kind of problem (login expired, no network, server error). Only those facts are kept, never a response or a login.

### Changed

- **Less to read.** Cards say the tool's name without "usage", a limit on course to run out reads "Runs out ~11:50 pm", and the session's length is told to screen readers instead of drawn. The longest lines in Settings, About and the introduction are about half as long, keeping every fact about what is read, sent and stored.
- **Usage credits lead with what is left.** A spend limit now reads "$5.74 left", with the limit and its period under it ("of $15 this month"), plus any balance the tool reports. Credits that are simply on no longer carry an On pill. Claude does not report your prepaid balance to the Ledge, so that figure stays on Claude's own usage page, a click away on its provider page.
- **OpenRouter says the dollars left.** A key with a spending limit now shows "$74.50 left of $100.00" under its bar, not only the percentage.

## [0.11.0] - 2026-11-30

### Added

- **Each tool's own limit notices.** Settings, Notifications, under When a limit is nearly used: each tool has a switch to mute its limit notices, and its own percentages to warn at. A tool you leave alone follows the shared ones.
- **A violet accent.** Settings, Appearance, Accent: tabs, focus and the calm end of every bar turn violet in place of blue. Amber and red still mean a limit is running low.
- **The island in the introduction.** A new scene shows the agent island at work on a small screen: a session working, another starting, one waiting for you as the island glows amber, then the island opening on its sessions and graphs.
- **Sessions as a tree.** Lines now join each session to what runs inside it, its subagents and the runs it handed to another tool. In the island, each tool's sessions hang from its ring.
- **Each graphics card.** On a Windows computer with more than one, the open island lists them under the GPU graph, numbered as Task Manager numbers them, with a card's temperature where its driver reports one ("GPU 0 13% · GPU 1 0% (58°C)"). The figure on the bar is still the busiest card's. With one card, its temperature shows on its own.
- **What the processor draws.** On Windows computers whose processor has energy meters, the open island says how many watts it draws beside the busiest apps ("21 W · Busiest: chrome 13%"). The processor's temperature, the graphics card's power and a Mac's power are not reported without an administrator or the maker's own tools, so they are not shown.
- **Subagents' share of a session.** Claude Code's recent sessions say what share of each session's new input and output its subagents used.
- **A warning when session files change.** If a tool's newest session files are read whole and have no usage in them, as if the tool had changed how it writes them, its Usage from local sessions says so, rather than quietly stopping. It clears once usage is read again.
- **The busiest apps.** The open island names the three busiest apps under its CPU graph ("Busiest: chrome 13% · Code 10% · ledge 2%"). Only their names and how busy they are are read, each second while the island shows its readings, and nothing is kept. On a Mac, only your own apps can be read.
- **Today's share of the weekly limit.** A weekly limit's row says how much of it today used ("41% used · 11% used today"), from the readings since local midnight. It shows once there is a reading from before midnight, or when the week began today.
- **A compact card.** Settings, Appearance, "Cards show: Limits only" keeps a card to the limits and leaves out the plan, credits and the folded sections. They are still on each tool's page in the Control Centre, through Details.
- **Why a session is waiting.** A session waiting for you now says whether it is asking your permission or asking you a question, on the cards, the island and the Control Centre ("Claude Code needs your permission"). Claude Code says so in its own session file; with instant updates on, Claude Code's, Codex's and Antigravity's hooks say so too. Only the kind of wait is kept, never what it asks.

### Changed

- **The island leaves the disk off to begin with.** CPU, memory, GPU and network are on; turn the disk on in Settings, Providers, Sessions, beside the others. A reading you already chose stays as you chose it.
- **The island looks like one of the cards.** It is drawn in the cards' dark surface rather than the strip's colourful gradient, and its graphs are headed like the cards' limits, in the same type and colours. Open, it keeps its width while its graphs update, rather than growing and shrinking each second with the busiest apps. Its readings take the limits' colours: a graph and its figure turn amber from 75% and red from 90%, on the bar too (the network, which has no ceiling, stays blue). Open, it has a card's padding all round, and its graphs sit apart from the sessions under a hairline.

### Fixed

- **The strip no longer jumps out in front of the Ledge as it opens.** It used to be pushed out over where the tab comes for a moment before it faded. Now it fades first, then the Ledge slides out, and on closing it comes back only once the Ledge has gone.
- **The busiest apps no longer jump when an app closes.** On Windows, when one of several processes of the same name exited, another could show for a second as far busier than it was ("python 24%" while python did nothing). The island now reads the counters that tell such processes apart, where Windows has them (Windows 11); an older Windows keeps the ones it has.

## [0.10.0] - 2026-11-27

### Added

- **A portable Windows version.** Each release now has `TheLedge-portable-x64.exe`, which runs without installing: download it and open it. It keeps its settings where the installed one does, and when a new version is out it offers the download instead of Install now. The installer still needs no administrator rights; the README now says so.

## [0.9.0] - 2026-11-27

### Added

- **Sessions inside WSL.** On Windows, Claude Code and Codex sessions running inside a WSL distro now show beside the ones on Windows, on the rings, the cards and the island, with the same working, waiting and finished states and, for Claude Code, the same model, effort and context line. Only distros that are already running are looked in, by asking `wsl.exe` which run every few seconds while WSL is up; a distro that is not running when it asks is never read.

## [0.8.0] - 2026-11-26

### Fixed

- **A setting or a pin is no longer lost when a virus scanner looks at the settings file.** Windows does not let a file be replaced while another program has it open, and a scanner or the search indexer opens a file for a moment after it changes; a switch then went back with "Couldn't save that", and a click on a ring did nothing. The Ledge now waits a moment and tries again, for its settings and every other file it keeps.
- **No more hover text on the strip, the cards and the island.** Pointing at a session, a reset time, the battery, a late ring or a card's refresh button brought up the system's own grey tooltip. Those words are now only read out by a screen reader.
- **A card or notice no longer shows a scrollbar it does not need.** A notice (such as "Codex has not updated in a while") whose title wrapped a moment after it was measured kept the shorter window and scrolled. A card now measures itself again as it appears, follows its content, and scrolls only when the screen is too short for all of it.
- **The island is never cut off.** With several agents at work, a long line or every reading on, the island outgrew its window and lost its left side. It now grows with what it shows, as far as the whole width of the screen (and its height, open); only then does a line end in an ellipsis, and a list taller than the screen scrolls.
- **A screen keeps its choices when it comes back.** Windows numbers screens again when one is turned off and on or plugged back in, so a screen chosen in Settings, or a spot the strip was pinned to, could end up on another screen or be forgotten. Each screen is now known by the monitor and the port it is plugged into (on a Mac, the display's own identity, so two screens of one model are told apart), and what you had set is carried over by itself the first time each screen is seen. A monitor moved to another port counts as a new screen.
- **In the middle of its side, the whole strip is centred.** On a laptop the strip sat half a battery's length off the middle, because only the rings were centred and the battery hung below them.
- **Unpinned, the Ledge follows the pointer again, in the middle of its side.** "Where I last put it" kept the Ledge on whichever screen it was last dragged to, so once you had dragged it anywhere it never followed the pointer again, and turning it back stayed where it had been dragged. Now dragging the strip to a spot pins it there, on that screen; **Follow the pointer** (in Settings, or in the strip's right-click menu while it is pinned) unpins it, and it goes to whichever screen the pointer is on, in the middle of its side. The island stays on your main screen wherever the strip is, unless you choose a screen in Settings. A saved "Where I last put it" becomes Follow the pointer.
- **The strip sometimes took no click, press or hover until the Ledge restarted.** At start-up its page could ask the app for its state a moment before the app had it ready, and a page whose first question failed never finished starting. The strip and the card are now made only once everything they ask for is ready.
- **A card unpinned on the strip could come back pinned** when the Control Centre saved its settings with an older copy of them. Pins are now changed only by the ring's click and Unpin all.
- **Always-on-top windows of the app you are using no longer stay over the Ledge**: a picture-in-picture video or a call's floating window went over the strip and the island for as long as you were in that app. Only that app's own menus, dropdowns and tips keep their place over it while you use them.
- **The Ledge stays on top of other apps' always-on-top windows.** A window another app keeps on top, such as a dictation overlay or the taskbar, could end up over the strip, the card or the island and stay there. The Ledge now checks every second and takes its place on top back, without taking the focus. It still steps aside while you use a menu or the Start menu over it, and folds away for full-screen apps as before.
- **The island no longer hops as it closes.** Its window keeps one size and the island is drawn in its corner; the window used to shrink at the end of a close, and for one frame the island was drawn off the screen. Everywhere the island is not drawn, the pointer passes through to the window underneath.
- **The island and the cards no longer open again from empty space.** Only what is drawn counts as under the pointer: the island's notch as it is at that moment, a card and its tail. Moving back into where the island was while it shrinks, or into the room left round a card for its shadow, no longer opens it again.
- **Sessions that were working showed as gone or unknown.** A session running a command showed as "Open" instead of working, and one in a long turn dropped off after half an hour although it was still writing. A session running a long command (a build, a server) dropped off after half an hour too. On a Mac no Claude Code session showed at all, and sessions kept in a second Claude Code folder (such as `.claude-vanilla`) never showed. Each is now read as working while it works, from every `.claude` folder in your home folder.
- **New models are priced as soon as they come out.** A model newer than The Ledge's own price list (Claude Fable 5.2 and Haiku 5.5, GPT-6.2 Sol and Astra, GPT-6.1 Terra) was left out of the estimated API cost. It now takes its maker's list price from OpenRouter's public model list, which the Benchmarks already read every 12 hours, and the estimate says so with the date.

### Changed

- **Everything leaves the way it came.** Whatever reveals something now hides it, on the same length and the same curve played back, so nothing snaps away any more. The island's list fades and sinks back into its bar while the notch springs shut round it, rather than vanishing as you move away, and moving back over it half way brings it back from where it was. The island rises up from behind the taskbar when it appears and sinks back behind it when it goes or the Ledge folds for a full-screen app. Menus and the Benchmarks hover cards spring away the way they sprang in. What springs keeps its spring both ways; everything else eases in and out. The island's logos grow into its bar and shrink back out of it, and in the open island a session that starts grows into its tool's list while one that ends goes the same way back. A notice that leaves the Overview's recent list fades away where it stood. Sorting the Benchmarks slides each row to its new place. Leaving Home for another page takes about half a second instead of over a second and a half.
- **Motion with a little life.** The strip's tab springs out of the edge, a card springs into place beside its ring, menus settle in the same way, and the highlight that follows you down the sidebar and along tabs arrives on a spring, as do switches, sections opening in the Control Centre, cards and rings sliding aside while you reorder them, and the tip that follows you across the activity grid. Moving from one ring to the next, the card's new content comes into focus as the old blurs away. Numbers, bars and rings never spring: they always show the true value.
- **A roomier title bar** in the Control Centre, so the name and mark stand clear of the sidebar.
- **Much lighter while your agents work.** The dotted trim round a ring whose agent is working now turns once every four seconds instead of all the time, in step with the island's logos. Turning without a pause kept the Ledge redrawing every frame for as long as an agent worked.

### Added

- **Pace at a glance.** Every limit with a known window now has a small tick on its bar, and on the strip's rings, where the window's time has got to: an arc or bar past the tick is using the limit faster than an even pace. The card says it in words too, "Plenty left", "On pace" or "Ahead of pace", unless the limit is on course to run out, which it still says instead.
- **The open island graphs the last minute.** Each reading you chose (CPU, memory, GPU, disk, network) has a small line graph of its last minute under the sessions, with its value beside its name; the network's shows receiving and sending as two lines. The memory in use and the two network rates sit under their graphs.
- **What a session works with.** Under each working or waiting Claude Code or Codex session, in the card, the tool's page and the open island, a quiet line says its model, its effort, how full its context is (as a share of the window for Codex, which says how big that is; in tokens for Claude Code) and the last tool it used. It is read from the end of the session's own log; what was said, and what a tool was given, is never kept.
- **Cursor and OpenCode sessions.** With What your agents are doing on, Cursor's agent chats and OpenCode's sessions now show beside Claude Code's, Codex's and Antigravity's: a working trim on the tool's ring, a row each in its card, its page and the island, and, for OpenCode, the model and how much its context holds. They are read from the transcripts Cursor keeps and the file OpenCode keeps, never what was said; OpenCode's show under OpenCode Go's ring, so that one has to be on.
- **The island shows disk and network use**, read as Task Manager reads them: the busiest disk's active time, and the busiest network connection's receiving and sending rates (a VPN carrying the same traffic as your Wi-Fi is not counted twice). Choose each reading in Settings. All readings now update every second.

- **Claude's limit resets and Fable's share of the week.** The Claude card and its page in the Control Centre list the resets your account can spend: full resets, which clear the 5-hour limit and the whole week, and Fable resets, which give back only what Fable used of the week. Each shows how many are left of how many ("2 of 3 left") and the last day to use the next one. Resets are spent in Claude, under Settings > Usage. The Ledge reads them every half hour as part of its usual request, under Claude Code's own name, because Anthropic lists them only to Claude Code. The Fable row also says how much of the weekly limit Fable has used, and how much it may use ("1% of the weekly limit, of up to 50%").
- **The agent island.** A small notch at the bottom right of the screen, just above the taskbar by the tray (the top right, when the Ledge is on the bottom edge), with a moving logo for each Claude Code or Codex session that is working, waiting for you or has just finished, and a line saying so ("2 working", "Claude Code is waiting for you"). A working logo turns and breathes every few seconds; a waiting one stands in amber with a soft glow. Hover the island, or hold the shortcut, and it grows open to show each tool's ring over its sessions; when what it says changes, the new words come into focus over the old. It stays on your main screen, by its taskbar, wherever you put the strip (or on the screen you choose for the Ledge under Settings), rather than jumping from screen to screen, and it goes back there by itself when a screen is turned off, unplugged or comes back. Its outline flares out of the screen edge and rounds over at the top, and those curves keep their size as it grows open, so it never stretches into a slope. Its numbers keep their room: counts have space for two digits and each reading for 100%, so the island stays the same width as they change. It hides while nothing is going on and folds away with the Ledge for full-screen apps. Off to begin with: turn it on under Settings, Providers, Sessions. **Glow when an agent needs you** (on to begin with) turns the island amber and names the tool while a session waits. It never makes a sound.
- **Room round everything that lights up, and one colour per agent state.** A row, a link, a fold's heading, a table's sort button, an icon button or a chip now has space round its words when you point at it, and its words stay lined up with the text around it; tables line up with the headings over them, the tab highlight sits inside its track, and spacing between like things is the same across the Control Centre, the cards and the island. What an agent is doing has one colour everywhere: blue while it works, amber while it waits for you, and the soft mint of the logo's ring when it has just finished, on the card's session dots, the ring's trim and the island's logos, which now glow softly in that colour.
- **Instant agent updates.** Turn it on for Claude Code, Codex or Antigravity on the tool's page in the Control Centre, under Live limits, and the tool tells The Ledge the moment a session starts, stops, waits for you or starts a subagent, through the tool's own hooks: the island and the cards show a wait for your permission or your answer at once, which the tools' files never say for Codex and Antigravity. The tool runs The Ledge for a moment in the background, so it is never slowed, and only the kind of event and the session's id reach The Ledge, never what was said, over a connection only your account can write to. The Ledge adds only its own entries to the tool's hooks file, keeps a backup, and takes them out when you turn it off; your own hooks and other apps' stay as they are. Codex asks you once to trust the new hooks in /hooks. Off to begin with; without it, The Ledge reads the files as before.
- **The island shows how your agents work together.** Open it and each session lists what runs inside it, a step in: its subagents at work, named by their kind (Explore, general-purpose), and the runs it handed work to in another tool, under that tool's logo, so a Claude Code session that starts Codex or Antigravity shows them under it rather than as separate sessions. The line says how many sessions are working and how many agents are at work inside them ("3 working · 5 agents inside"). Click a session to bring its terminal forward. Antigravity's sessions and subagents show too, from its own list of conversations.
- **CPU, memory and GPU on the island.** The island shows how busy the computer is, read the way Task Manager reads it on Windows and Activity Monitor on a Mac: the processor, the memory in use and the graphics card's busiest part, each with its own switch under Settings, Providers, Sessions. Open the island for the memory in gigabytes. With a reading on, the island stays up even when no agent is working. Readings are taken every two seconds while the island shows them, and never kept.

## [0.7.0] - 2026-11-06

### Added

- **The Ledge for Mac, in beta.** The same app on macOS 14 and later, Apple silicon and Intel: the strip, rings and cards, the Control Centre, the menu bar icon (a click opens the Control Centre, a right-click the menu), ⌘⌥L (or ⌃⌥⇧L), a Dock icon only while the Control Centre is open, and the Mac's own words for its folders and the Keychain. It sits right across screens of different scales. Download the `universal-beta.dmg` from the release, or use **Download for Mac** in the README.

## 0.6.0 - 2026-10-17 (not released on its own; ships in 0.7.0)

### Added

- **Put the tools in your own order.** Hold a ring on the Ledge for a moment and drag it up or down (along the strip on the top and bottom edges), or drag the handle on a tool's card under Settings, Providers (or use the arrow keys on it). The rings, pinned cards, sidebar and Settings all follow the same order.
- **Seven more providers, each off until you switch it on** under Settings, Providers. OpenRouter shows a key's spending limit (or what it has spent when it has none), DeepSeek your balance in every currency, Apify the month's usage against your plan, Kimi Code its 5 hour and weekly windows, OpenCode Go its 5 hour, weekly and monthly windows, GLM (Z.ai) Coding Plan its session, weekly and monthly allowances, and Ollama Cloud the share of your allowance used. A provider with a balance and no limit has no arc on its ring, only its amount on its card. A reply The Ledge does not recognise shows as a problem and keeps the last reading, never 0%.
- **API keys, only for the providers that need one.** The Ledge uses `OPENROUTER_API_KEY`, `DEEPSEEK_API_KEY`, `APIFY_TOKEN`, `OPENCODE_API_KEY`, `ZAI_API_KEY` or `OLLAMA_API_KEY`, a key a tool already keeps (Apify's login file, OpenCode's `auth.json`, a Z.ai key in Claude Code's settings), or a key you add on the provider's card, with Save beside the field. A key you add is kept in Windows Credential Manager and shown back only as its first few characters and dots. Each key goes only to its own provider, read-only, at most every five minutes. Kimi Code is read from the Kimi CLI's own sign-in, which The Ledge never renews or changes.
- **The Ledge can sit on any edge of the screen.** Settings, General, Position has Screen edge (left, right, top or bottom; right to begin with), Monitor when you have more than one screen (a screen, or "Where I last put it"), listing one screen per line with its size, and Reset position. **Identify screens** shows each screen's number, as the Monitor choice names it, in large type in the screen's bottom-left corner for a few seconds, with its resolution under it.
- **Drag the open Ledge** by anything but a ring to slide it along its edge, or let go near another edge to move it there. Where it sits is remembered for each edge and screen, and survives a change of resolution. On the top and bottom edges the rings run across the strip and the cards open inwards. The taskbar is never covered.
- **What your agents are doing.** While Claude Code or Codex is working, a dotted trim turns round the outer edge of its ring; when Claude Code is waiting for you, a soft amber disc lies over the ring; when a session finishes, the trim gives one soft pulse. Under reduced motion the trim stands still.
- **Sessions on the card.** The card and each tool's page list up to five sessions by project folder ("Working for 4 min", "Waiting for 2 min", "Finished 3 min ago", then "Idle"), and the sidebar's small rings show the same. Only each session's status, its project folder's name and any name you gave the session are read from the files the tools already keep, never what was said. Codex's files record no waiting state, so Codex only ever shows working. One switch, "Show what my agents are doing" under Settings, Providers, on to begin with.
- **Updates you choose to install.** When a newer version is out, a notice offers **Install now**, **Later** and **See what's new**. Install now downloads it, shows how far it has got, installs it and restarts The Ledge. Nothing is installed unasked, and each update's signature is checked before it runs. A check that cannot be made says "Couldn't check right now" and nothing else. With Check for updates off, no request is made.
- **Activity on the Overview.** A year of days from your Claude Code and Codex sessions, as a contributions graph at the top of the page: both tools or one, tokens or sessions, with a tip on each day. Tiles under it compare today with a typical day and the last 7 days with the 7 before, and show your current streak, your best and your busiest day. Each tool's page shows its own year above its daily chart.
- **Estimated API cost.** Usage from local sessions shows what the same tokens would cost at the vendors' list prices, today, over 7 days and over 30, on the Overview and on each tool's page. A model without a known price is left out of the totals. The Overview also lists your top projects (one row for a repository used from both tools), your top models by their usual names, and each tool's part.
- **Reading health.** A card at the end of the Overview shows, for each tool, how recently it was read, where the reading came from and the last thing that went wrong, in plain words. It folds into one line while every tool is up to date, and each tool's page has the same facts in one line. **Copy diagnostics** copies those facts for a bug report, with no login, account detail or file location in them; if copying does not work, the text appears in a small box to copy by hand.
- **A quiet sign that a reading is late.** When a tool has not been read for a while, its ring dims a little and shows a small clock, and the last numbers stay. After an hour without a good reading you get one notice, which you can turn off under Settings, Notifications, "When a provider cannot be read".
- **The last numbers survive a restart.** Each tool's last good reading is kept (limit names, percentages, reset times, the plan's name and when it was read, nothing else) and shown dimmed, with its real age, until a fresh reading replaces it.
- **Tools that are installed but not signed in** are listed in Settings, Providers as "Installed, nothing to read yet", with what to do, instead of not appearing at all. **Auto detect** finds the tools and keys on this PC and lists them: each tool, how it was found (Installed or Key set), what turning it on shows and whether it is on, then one button to turn on the rest. Antigravity's command-line tool, editor and combined install are all looked for.
- **Provider Status.** A page with a tab for each provider you show, read from each vendor's own status page, including Kimi (Moonshot AI's) and OpenCode Go (OpenCode's). Each card leads with the level for your tool and names its affected parts (a component in one of the vendor's groups is named with its group, "External services · AWS EC2"); a worse level elsewhere at the same vendor is a line under it ("Other Claude services: Partial outage"). It shows the current incident with its latest update and when it started, any planned maintenance, and a link to the vendor's status page; a calm card says "All systems operational, checked 2 min ago". A card offers Reconnect when its provider is signed out and Update when its tool has a newer version, and the whole card opens that provider's tab, which lists its incidents, then its components, then any planned maintenance. **Check now** checks at once.
- **Outage notices** only for the tools you show, each with its own switch under Settings, Notifications.
- **Tool update and new-model notices.** Once an hour The Ledge looks for a newer Claude Code or Codex and for models a tool has started to offer. A new version shows a notice with an Update pill and an Update button that runs the tool's own update in a terminal; a new model shows a notice with a New pill. Each has its own switch under Settings, Notifications.
- **Benchmarks: coding models side by side.** One table with a row per model and a column per coding benchmark: Terminal-Bench 4.0, DeepSWE, CursorBench and FrontierCode, with FrontierSWE and Standing off until you turn them on. Each cell is the model's best score, with the effort it used and its measured cost per attempt or task; hover it for the interval, the harness and the run date. Each column says who runs it and how recent its newest result is.
- **Find and compare.** Filter by Anthropic, OpenAI, Google, xAI, Others or My providers (the makers of the tools on your Ledge), and search by name: matching models are suggested as you type, each once, whole-word matches and newer models first (arrow keys to move, Enter to add one to the comparison and show its row, Escape to close), while the table filters. Pin up to three models to keep them at the top of the table, from one run to the next. To compare, tick two to four models: a tray at the foot of the window lists them, and Compare shows them side by side under the table (each benchmark's best score with its effort and cost, Standing, and each model's facts). Save a comparison under a name to open it again later, change its models, rename it or delete it; a model that is no longer listed says so. The table shows 10, 25 or 50 models a page and remembers your choice, with numbered pages beside Previous and Next; pinned models head every page. Models with no result are left out until you turn on Show models without results.
- **A chart and each model's details.** The chart plots score against measured cost (log scale) for Terminal-Bench 4.0, DeepSWE or CursorBench, never list price, with a colour for each maker that reads in every theme. Hovering a dot shows that model's card, which the Control Centre's edge never cuts off; clicking it turns the table to that model's page. Opening a model shows its context window, max output, knowledge cutoff, retirement date, list price, and every effort level's score, cost and tokens.
- **Where the Benchmarks numbers come from.** Terminal-Bench 4.0 from tbench.ai, the other benchmarks from Epoch AI, and model details and list prices from OpenRouter, all without a key, about every 12 hours, listed under the page's Sources. A free Artificial Analysis key adds its coding and agentic indices and speed: paste it in the page's settings (kept in Windows Credential Manager) or set `ARTIFICIAL_ANALYSIS_API_KEY`. Arena's chat rankings are a link.
- **A new introduction** on first start: five scenes on example readings, using the real Ledge and its real card. The first shows the Ledge on the screen's edge with each tool's card sliding out in turn, the last leading back to the first and round again (a card you pick stays for a moment, then the round carries on); each card shows what a real one does: the plan, the other limits, a working session, credits and usage by model. The second shows each state a ring can be in, named beside it, every ring sweeping round as a refresh lands, and a ring pinned. Then a pace warning, your own tools with their switches and Auto detect, and the shortcut pressing its keys and lighting the tray icon. A step track at the top can be clicked or walked with the arrow keys. **Show the introduction again** on About, or a triple click on Home, plays it again and saves nothing. Under reduced motion it only fades.
- **Hide from screen sharing and recordings** (Settings, General) keeps The Ledge and the Control Centre out of screen shares and recordings while you still see them. Needs Windows 10 version 2004 or later.
- **Fold away for full-screen apps** (Settings, General). While a game, video or presentation fills the screen, The Ledge hides and its notices wait; move the pointer to the edge to bring it back.
- **Battery.** On a laptop, the strip shows the charge beside the rings, filling green, then amber, then red as it drops. Desktops without a battery see nothing.
- **The tray icon** says how much headroom each tool has left, in its tooltip and at the top of its menu.
- **Local crash reports.** If The Ledge stops unexpectedly, it saves a short report on this PC: the version, the system and where it stopped, with no keys, usage numbers or user name. It keeps the last five, About can open their folder, and nothing is sent anywhere.
- **Developer mode** (Settings, General), off to begin with. Environment variable names, file locations, hosts, raw status codes and where each agent state came from appear only when it is on; the plain sentence is always there. It changes the open window at once.

### Changed

- **About's last section is now Licence and thanks.** It names the licence, the Functional Source License (FSL-1.1-MIT): free to use, read, change and share, but not to build a product or service that competes with The Ledge, and each release becomes MIT two years after it comes out.
- Cursor is no longer labelled experimental.
- **Antigravity now comes before Cursor** everywhere the tools are listed: the rings, the sidebar, Settings, Provider Status and About.
- **A provider's switch is the whole story.** Off means off everywhere: its usage, status page, newest version, session files, live limits and agents are not read, it raises no notice of any kind, its notices leave Recent notices, and its page says it is turned off with a button to turn it on. On means on everywhere, in the same order on every page: a tool that is on but signed out shows as Disconnected with Reconnect, never made-up numbers. A signed-out tool can be switched off, and Auto detect and the Providers cards offer to turn on a tool found on this PC that is off. A fresh install turns on only the tools it finds on this PC (an installed tool's folder or a key's environment variable, checked for presence only); with none found, nothing is on and the introduction, the Overview and the sidebar say where to choose them. Existing settings are not changed. A tool turned on while a refresh is running is read as soon as that refresh ends.
- **Settings and history move to a new folder name by themselves; nothing to do.** The data folders are now `com.vikashchand.ledge` under `%APPDATA%` and `%LOCALAPPDATA%`, and your settings, history and window state move there on the first start. The installer's publisher is now Vikash Chand; installing over an older version still upgrades it in place.
- **Titles use Monocraft**, an open-licence pixel font (SIL OFL 1.1), in place of a font that came with no licence. The look is the same; titles are a little wider.
- **The Overview starts with what needs you.** Activity comes first, then Limits at a glance, which names the tool with the most headroom and the next reset ("Claude 5-hour: Resets in 1 h 12 min"). A limit that will run out before it resets says "Runs out" and when, in amber. Older models' weekly windows are folded away, as on the card, and a reading that is no longer current keeps its numbers with "As of 25 min ago". Then, only when there is something to say, the agents working or waiting for you (waiting first) and any outage at a provider you show. Usage from local sessions follows, then the notices The Ledge has shown since it started (each opens its provider), then Reading health.
- **Each tool's page reads as its card unfolded.** Limits and Sessions, then the year's Activity, then credits, plan and resets (with Codex's Reset now), then how this window's limits climbed and where they went, then Usage from local sessions, with Live limits at the end. Its header shows the tool's own ring with the logo inside. A signed-out provider wears an amber badge, as something that needs you, and its sign-in command (such as `cursor-agent login`) is shown as code.
- **One Settings page.** General, Providers, Notifications, Appearance and Keyboard are sections of a single page instead of five. The sidebar's Settings entry opens and closes the list of sections, and choosing one scrolls to it. General is grouped under Start-up and updates, Position, Full-screen apps, Screen sharing, Refresh and Advanced (Developer mode), and the agents switch under Providers sits under a Sessions title. Each setting says what it does and what turning it off costs. Settings, Providers shows the same cards as the introduction, with Auto detect after them. Notifications are grouped by event (a limit nearly used, a provider outage, a provider that cannot be read, a tool update, a new model, and a test notice), and Keyboard shows the shortcut as its keys.
- **About is a page of its own** at the foot of the sidebar. It opens with the version and Updates (with Check now), links to the repository, releases, README, changelog and Report an issue, and Show the introduction again. Then What it shows (live miniatures of a ring, a card, a pace warning and the agent signs, and each tool's limits), Shortcuts, Privacy, Crash reports when there are any, and the credits with the licences of the fonts and icons.
- **About's Privacy names every place The Ledge talks to**: each tool's own usage service, then the public pages it reads with no login (each service's status page, the npm registry for tool versions, GitHub for updates while Check for updates is on, and the Benchmarks sources). It says what Usage from local sessions and the agent signs read, that a provider switched off is never asked for your usage, where keys are kept, and what is kept on this computer.
- **The sidebar** lists Home, Overview, Provider Status and Benchmarks, then a page per tool, then Settings and About.
- **Home plays its opening every time the Control Centre opens**, from the tray, the shortcut or the menu, as soon as the window can be seen. The sidebar's entries slide in one after another and each tool's small ring draws its arc, and The Ledge's name loads in pixel by pixel, in the font's own pixels, softly and with a light glitch, before it settles crisp.
- **Cards that sit still.** A card is centred on the ledge and only its height changes; its curved tail, in the ledge's own shape, slides to the ring you point at. Pinned cards glide into place, a notice opens level with its tool's ring, and the strip, tab and rings open and close in one smooth chain.
- **Rings say more.** A ring with no data yet fades and shows no number, and a tool whose sign-in is lost shows a disconnected mark over its ring.
- **The Ledge's cursors.** A pointing hand over a ring (a click pins its card), an open hand everywhere else on the strip, and a closed one while it is being dragged.
- **The right-click and tray menu is The Ledge's own.** It opens where you click and starts with **Open Control Centre** (what a left click on the tray icon does), then Refresh now. A left click on the strip, a card or the menu closes it, and Windows' own menu no longer appears anywhere but in text fields.
- **Refresh answers everywhere at once.** Choose Refresh now, or press any Refresh button, and every ring, card and page showing that tool turns together, a band of light runs along the strip once, and the button you pressed lands with a check. A press within a tool's minimum gap (three minutes for Claude, one for most tools) still answers, without asking that tool again. Refresh now also checks the services' status, at most every 30 seconds. The Overview has Refresh all and Provider Status has Check now.
- **Loading and changing numbers.** Cards and pages show placeholder rows shaped like what is coming until the first numbers land, and empty or failed states are a small block with an icon. Percentages, totals and "updated" times roll over to their new values, and usage bars glide from the last reading instead of jumping.
- **One look across the Control Centre.** Every page has one title, the same section headings with their controls at the end of the row, the same tabs, pills, tables and buttons, and one spacing rhythm, so a caption never sits on what it describes. A table wider than its card scrolls inside it and fades at the side with more to see. Switches such as Show models without results and the warning percentages look like chips with a soft accent when on. The brand buttons (About's author links, the introduction's Start button, the star invite) use The Ledge's own navy-to-teal gradient.
- **No focus outlines.** A control the keyboard is on looks the way it does under the pointer, and only for the keyboard: opening a menu or a page with the mouse no longer lights a row or a button. Moving through tabs with the arrow keys moves the highlight at once.
- **The Control Centre window** opens at 1008 by 720 every time, even after you made it larger, and is sized before it appears. It is never smaller, and is tall enough for the whole sidebar. Benchmarks widens it to 1280 and puts it back when you leave.
- Text in the app can no longer be selected, except in text fields. There are no em dashes in the app; a hyphen stands where a figure is missing.
- **A limit whose use is not known says so.** A limit that has reset since the last good reading, or one a tool lists without a number, shows "Usage unknown" with its name and reset time instead of 0%, and is left out of the rings, the warnings and the history.
- **Tighter security inside the app.** Each of The Ledge's windows can reach only the settings and actions it needs, and every change one of them asks for is checked before it is made.

### Fixed

- **The Ledge no longer closes by itself after running for many hours.**
- About shows the shortcut that actually works (Ctrl+Alt+Shift+L when another app holds Win+Alt+L, or says when neither could be set), and its Privacy section now names both of The Ledge's folders and Windows Credential Manager, and no longer lists Artificial Analysis among the pages read without a key.
- Choosing Open Control Centre from the Ledge's menu or the tray while the Control Centre is already open brings it forward on the page you were on, instead of going back to Home.
- A provider that stops answering can no longer hold up the others: every reading gives up after two minutes and keeps the last numbers, and refreshing starts again by itself if it ever stalls.
- **A limit with a missing field is still shown.** When a tool leaves out its percentage but gives what is left, or the amounts, the limit is worked out from those; a limit the tool says is reached shows as used up, never as 0%. A reply with no usable numbers keeps the last reading, marked as late.
- A very long history of Claude Code or Codex sessions is read in small pieces, so it no longer holds up the rest of The Ledge, and files already read are not opened again.
- A share that rounds to 100% but is not all of it (a surface's share of activity, Cache reuse, older models) reads ">99%", as one that rounds to nothing reads "<1%".
- A project in your home folder itself is called "Home folder" in usage by project and where a limit went, never your account's name.
- Pinned cards always stand side by side in one row. Unpinning one could leave the others stacked; on a screen too narrow for the row, it now scrolls sideways.
- Notice titles keep their colour when a limit expires or renews.

### Under the hood

- Tauri 2.12, with a patched copy of tao 0.37.1 in `src-tauri/vendor/tao` that fixes the crash after many hours (its Windows event loop is shared with `Arc` instead of `Rc`); CI checks that the patch still applies.
- Vite 8, Vitest 5, TypeScript 7 and jsdom 30. Building from source needs Node 22.22.2 or later and pnpm 10.
- A new version of any dependency is taken only once it has been out for 7 days (pnpm and Dependabot).
- Biome formats the TypeScript, JavaScript and JSON and lints those and the CSS; `pnpm lint` is one of the checks every change must pass.
- The code, design system and strings every window shares are the `@ledge/shared` workspace package (`packages/shared`), with no Tauri dependency, ready for the phone app; the Tauri-bound front-end code is in `src/desktop`.
- A pnpm workspace with the first folders for Phone Link (`phone/`, `relay/`, `protocol/`), checked by their own workflow.
- The unused `@tauri-apps/plugin-autostart` package is gone; starting at login is the app's own Rust code.

## [0.5.0] - 2026-09-30

### Added

- **Data a vendor adds shows up by itself.** A limit or credit a provider starts
  sending that The Ledge has no name for (Claude's cloud session credits, a
  Codex code review limit, Cursor's plan allowance, Antigravity's extra credit
  packs) now appears as its own row, shaped like the ones it recognises. When a
  provider sends something The Ledge can't place, the Providers page says so.
  Claude's cloud session credits show under their own name, apart from usage
  credits.
- **Reconnect.** A provider whose login has expired or is missing reads
  "Disconnected" on the Providers page, with a Reconnect button that starts the
  tool's own sign-in (`claude auth login`, `codex login`, `cursor-agent login`
  in a terminal window; Antigravity's app for Antigravity). The Ledge never sees
  or keeps your login: it waits and switches to Connected once the tool has
  signed you in.
- **Newest models first.** Claude's per-model weekly limits list the newest
  generation first, and an older generation of the same model folds under
  "Older models". Codex's model availability and shared-limit lists follow
  Codex's own ranking. Where there's no reliable way to rank, nothing is
  hidden and the vendor's order is kept.

### Changed

- The Control Centre can't be made smaller than 820 by 560 pixels, so nothing
  in it is cut off or needs to scroll sideways.
- Notice cards leave more room under their buttons.
- A limit that resets within a day shows the clock time ("Resets at 9:40 am"),
  never a countdown; hovering over it says how long that is.

### Fixed

- The Home page scrolled sideways because of the soft shade behind its title.
- After signing in again (through Reconnect or the refresh button), Antigravity,
  Claude and Cursor pick up the new login at once instead of up to two or ten
  minutes later.

## [0.4.0] - 2026-09-29

### Added

- **Control Centre:** one window for every limit and setting, opened from the
  right-click menu, a card's Details link, or a tap of Win+Alt+L
  (Ctrl+Alt+Shift+L if another app holds it; either can be changed or turned
  off on the Keyboard page). It always opens on Home; a Details link opens
  that provider's page. The Overview lists every limit, current sessions
  first, with usage from local sessions below; each provider has a page of
  its own; the Providers page shows each provider's status with a switch to
  show it or not; About says what The Ledge is, who made it, and links to
  the README, releases and repository, and to the author's page and GitHub.
- **Hold the shortcut** to see every provider's card at once, until you let
  go. Pinned cards are left as they were.
- **A tray icon:** a click opens the Control Centre, a right-click shows the
  panel's menu. Minimising or closing the Control Centre sends it to the
  tray.
- A signed-out or failing provider has a button on the Providers page to
  check it again straight away.
- **Home:** The Ledge's mark and name over a moving gradient, with a short
  opening each time it appears.
- **Live limits:** Claude Code's and Antigravity's status lines, and Codex's
  session files, bring new numbers within seconds of each reply. Off by
  default. While on, it changes the `statusLine` entry in Claude Code's or
  Antigravity's settings; turning it off puts yours back exactly.
- **Where a limit went:** on the Claude and Codex pages, each project's share
  of the current session or weekly limit, in points of the limit. Codex's
  comes from its own numbers after each turn; Claude's is estimated from
  each project's tokens. What no local session explains is Elsewhere.
- **Usage from local sessions** for Claude Code and Codex: tokens by day,
  model, project and session, from files already on your computer. Only
  counts are stored. Off by default.
- **Pace warnings:** "At this pace, runs out Tue, 3:00 pm", and each provider
  page charts how its limits have climbed this window.
- **Reset now** for Codex: spend a held usage-limit reset after a
  confirmation. A retry never spends two, and the card says when the next
  held reset expires.
- Limits can read as what's left ("60% left") instead of what's used.
- Codex's usage by feature and by surface, beside usage by model. A model
  OpenAI is retiring says when, and what to switch to.
- Links to each vendor's own usage page.
- Claude Code kept elsewhere with `CLAUDE_CONFIG_DIR` is found.
- An open card glides to the next ring you hover.
- Rings and bars have names a screen reader announces.
- Each release publishes `SHA256SUMS`.
- A card says when a new version is out (GitHub is asked once a day; switch
  it off under General), and now and then one asks for a star on GitHub:
  Later brings it back in four days, and starring ends it.

### Changed

- A new look: a new app icon; the edge panel in the icon's navy-to-teal
  gradient; one type system (Inter, with the pixel face Minecraft for
  titles); in the Control Centre, the sidebar and pages float on the
  gradient as one translucent glass, with no coloured borders, and every bar
  fills in the same way as its page opens.
- The right-click menu is down to Refresh now, Open Control Centre, Unpin all
  cards and Quit; every setting lives in the Control Centre.
- A ring follows its current session, and turns red when any other limit is
  at 90 % or reached.
- Every card names limits the same way: Current session, Weekly, Monthly,
  with what a limit covers after a dot ("Weekly · Fable").
- The current session also shows the time left ("resets in 3 h 54 min").
- "% used" turns amber at 75 % and red at 90 %, like its bar.
- Codex's usage by model lists every model Codex offers, newest first, with
  older generations folded.
- Cards keep what you need in view and fold the reference details, one
  section at a time, remembered across restarts.
- While starting, a card says "Getting the first numbers…" instead of
  "Nothing to show yet".
- Notices say plainly what happened and when the limit resets, and have no
  coloured stripe.
- Quieter, shorter motion; no text smaller than 10.5 px; one set of colours
  for bars, notices and errors; sentence case throughout.
- All text meets the WCAG AA contrast ratio in every theme.
- One spacing scale across the Control Centre and the cards: text never
  sits against the buttons under it.
- A long limit name ("Weekly · Claude & GPT") breaks after its dot, so its
  reset time stays beside it.

### Fixed

- A spent Codex session also marked the weekly limit reached, with a notice
  naming the weekly reset.
- A console window opened beside the app when it was started from the Start
  menu or at login.
- Antigravity's Gemini rows always read 0 %.
- Cursor's Auto and API pools are separate allowances: each now has its own
  bar and can turn the ring red.
- Codex's usage by model counted the same work twice.
- Codex's model list could lose new models; The Ledge now asks Codex for it.
- An expired Claude or Antigravity login showed as signed out. It now says to
  open the tool once, and keeps the last numbers.
- A provider that keeps failing is retried less often on its own (1 minute
  rising to 15), without holding back the others.
- A rate limit no longer locks the refresh button for up to an hour.
  Automatic retries wait at most 15 minutes, and Claude is asked once per
  poll.
- A limit whose reset had passed kept its old percentage while refreshes were
  failing.
- Pinned cards that didn't fit ran off the screen; they now wrap into rows.
- A card taller than the screen ran off the bottom; cards now scroll inside,
  and stay where they appeared when a section opens.
- A scrollbar flickered when moving between rings.
- Notices didn't appear while cards were pinned.
- Codex showed the previous account's history for up to an hour after
  switching accounts.
- A ring and its bar round the same way: "<1%" for a trace, and never
  "100%" for a limit that hasn't stopped you.
- Claude's newer response format could never show "Limit reached".
- Smaller fixes to Codex (model names cut off), Claude (a reset time that
  moved on every refresh), Cursor (unlimited plans, billing-cycle wording, CLI
  logins), Antigravity (credits, pool names) and demo cards.

## [0.3.0] - 2026-09-23

### Added

- Pin cards open. A pinned provider wears a second, light ring around its own,
  so one look at the strip says which cards are on show; the usage ring itself
  never changes for it. Click a ring and that provider's card stays on screen;
  click more and they line up side by side with a gap between them. While
  anything is pinned the strip can be picked up and slid up or down the right
  edge, and the cards move with it. Where you left it is remembered for as
  long as anything stays pinned, and unpinning puts the panel back where it
  normally lives. The pinned set survives a restart. Clicking a ring again
  unpins it, and **Unpin all cards** in the menu clears them.
- Choose which percentages raise a warning, under **Notifications → Warn me
  at**: 50, 60, 75, 80, 90 or 95. Each limit is still tracked on its own, so a
  per-model limit such as Claude's Fable warns about itself by name. Choosing
  none silences warnings while leaving the limit-reached and reset notices,
  which are not warnings.
- Codex: usage broken down by model over the last seven days, which is the
  only per-model figure Codex publishes. Read at most hourly, and a failure
  there never affects the limits.

### Changed

- Codex's extra weekly bucket was labelled "Luna Reserve", a name built from
  the model whose picker entry it borrows. It is a spare pool rather than a
  limit on that model, so it now carries Codex's own name for it and states
  its window. The borrowed model keeps its place among those sharing the
  pooled limits.
- Every extra limit now says which window it covers.
- The `User-Agent` sent to Anthropic carried a made-up version number. It now
  reports the version of Claude Code actually installed, and sends a plain
  `claude-code` when that cannot be read rather than inventing one.
- Anthropic's endpoint is left at least three minutes between calls whatever
  refresh interval is chosen, because a 60-second poll is reported to trip its
  limiter and its rate-limit response carries no usable retry time.
- A notice still waits for **Close**, but one left unattended for ten minutes
  now stands down, so the panel is not left pinned open on one screen. What it
  was about stays on the provider's card.

### Fixed

- Every bar and ring is now coloured by how full the limit is, on one scale
  for all four providers. Claude's rings and bars used its brand colour at
  every percentage, so 5 % and 99 % looked identical - the one thing a bar
  exists to tell apart. Blue below 75 %, amber to 90 %, red above; blue rather
  than green because blue against red stays legible for the commonest colour
  blindness.
- The ring now shows the limit closest to stopping you rather than the first
  one listed. Folded away the ring is all there is to see, and it was reading
  a calm 9 % for the session while a per-model limit sat at 99 %.
- Cursor drew Auto and API as limits of their own when they are parts of the
  included allowance and add up to it. They are now named under the one bar
  they make up.
- A Claude limit is only called the tightest when it is also the fullest. The
  fullest limit is now marked on every provider's card, the same way, and only
  when it is high enough to act on - so the card and the ring always agree.
- A reset over an hour away read as a countdown to add up in your head
  ("Resets in 4 h 37 min"). It now reads as the clock time it resets at
  ("Resets at 12:37 pm"), or the day and time once it is a day or more out,
  the same as it already did further out. Under an hour still counts down,
  since "in 12 min" is something to act on. Applies everywhere a reset is
  shown: every card, and the in-app notices.
- Codex reported a limit with no percentage and the card drew it as 0 %; a
  limit the vendor does not know is now left out, as it already was for
  Claude. Absurd window lengths from a vendor (negative, non-finite, or longer
  than ten years) no longer overflow the reset arithmetic or format into a
  nonsense label, and a window of, say, 30 minutes is labelled "30 min"
  rather than rounded to "1 h".
- A Claude weekly limit scoped to a surface, with an empty model name beside
  it, was labelled from the empty name and then dropped as a duplicate of the
  next such limit; the empty name now falls through to the surface's.
- Codex's "Usage by model, last 7 days" now says when its data is from
  ("data as of 22 Sept"), since OpenAI recomputes it about once a day.
- A manual refresh of one card and the regular round could fetch the same
  provider at once, and the older answer could overwrite the newer; each
  provider is now fetched by one of them at a time.
- A failed save of a rate-limit cooldown was never retried, so a restart
  polled the vendor straight away.
- A provider in cooldown with cached numbers showed its message twice. "Resets in 60 min" no longer appears
  for a second before the clock time takes over, and "updated 120 min ago"
  now reads as hours or days.
- A long limit name beside its reset time wraps instead of being cut to
  "5-…".
- The id a pinned-card click sends is checked against the known providers
  before it is saved, and three credential files are read through the same
  size cap as the rest.
- The line under a card's name ("Max 5x · updated 3 min ago") could lose its
  "updated" half to a long plan name; it never does now, and long model names
  beside a status keep more of their text for the same reason.
- An empty currency or note from a vendor no longer leaves a stray space or
  separator, and a negative breakdown percent reads as 0 %.
- package.json and Cargo.toml now declare the licence the repository has.
- Every GitHub Actions step is pinned to a commit rather than a moving tag.
- The README says what has and has not been verified on a live account, and
  how much screen four pinned cards need.
- A reset time could flicker between two adjacent minutes from one refresh
  to the next ("Resets Wed, 8:59 am", then "9:00 am", then "8:59 am"),
  because a vendor's timestamp can sit a fraction of a second either side of
  the minute and formatting only ever truncated the seconds. Reset times are
  now rounded to the nearest minute before being read, and the day rolls over
  with them, so a reset at 23:59:59.7 is tomorrow's midnight.
- Codex reset credits read "0 available" while the account held one that was
  not applicable yet. The vendor reports how many are held and how many apply
  right now, and this is the latter, so it now reads "0 usable now" - true of
  whichever number it is.
- The credits row said what had been spent ("$13.33 / $30") but not what was
  left, which is the figure to act on and the one the vendor's own page leads
  with. It now carries "$16.67 left this month" underneath, worked out from
  the two numbers already there, so nobody has to subtract. A vendor that
  says something itself about its credits is still never talked over.
- A limit that is spent says "Limit reached" instead of being dimmed, which
  had faded out the one row that mattered most.
- A limit at 0 % draws no bar at all, matching both its number and its ring.
- Percentages no longer round into a state you are not in: 99.6 % reads 99 %,
  and anything under 1 % reads "<1%".
- On and Off credit states are no longer coloured like warnings, so the pills
  stop competing with the usage bars.
- Reset times and captions are legible rather than faint, and a refresh error
  appears above the numbers it casts doubt on instead of below them.
- A Codex window whose length the vendor did not state no longer borrows
  Anthropic's wording for it.
- The demo card no longer shows a Claude model name on another vendor's ring.
- An unlimited Cursor plan no longer reports 0 % of a limit it does not have.
- Warnings repeated at every launch. What has already been announced now
  survives a restart, and each record remembers when its window resets so a
  limit that cleared while the app was closed starts the new period fresh.
- A countdown was hidden for up to two minutes on a window that had only just
  started. Codex states its remaining time, so that case is now settled
  exactly; where only a reset instant is given the tolerance is four times
  tighter.
- Cursor's login is also read from the write-ahead log beside its database,
  where a freshly written token can still be, and a longer token is no longer
  skipped.
- A notice standing down could take the ones queued behind it with it,
  unseen, while the panel slid back out. Found by a review of this release.
- Tests read the same on every machine. They formerly assumed this machine's
  timezone and locale, so seven of them failed the first time CI ran.

### Known limitations

- Cursor has still not been checked against a live account.
- Antigravity publishes no usable per-model usage. Its per-model endpoints
  report the same figure for every model, with a reset time that moves on
  every call, so nothing per-model is shown for it.
- The installer is not code-signed, so SmartScreen warns on first run.

## [0.2.0] - 2026-09-21

First release.

### Added

- A panel on the right edge of the screen with one ring per tool: Claude Code,
  Codex, Antigravity, and Cursor (experimental). Hovering a ring opens a card
  with that tool's limits.
- Session, weekly and per-model limits, the plan you are on, credits, and a live
  countdown to each reset. A limit you have not touched shows no countdown,
  because its clock has not started.
- Claude Code: weekly usage broken down by surface, and the limit closest to
  stopping you is marked.
- Codex: the 5-hour and weekly limits are one pool shared by every model in the
  picker, and the card names them. Luna Reserve is shown as the fallback it is,
  rather than as a limit on one model. Also plan, credits, reset credits, spend
  limits on usage-based plans, and which models are gated.
- Antigravity: 5-hour and weekly limits for each of Google's two model pools,
  plan, AI credits, and which models share each pool.
- Cursor: included usage, Auto and API usage, plan, on-demand spend, and the
  billing-cycle end. Team and enterprise seats fall back to overall or pooled
  usage.
- Notices in the app's own style, beside the ring they belong to, at 90%, 95%,
  when a limit fills up, and when it resets. Nothing is sent to the Windows
  notification centre.
- One panel across several monitors: it follows the cursor to the right edge of
  whichever screen the cursor is on, at that screen's scaling. Where two screens
  meet, the cursor has to rest on the strip briefly so crossing over does not
  open it.
- Settings in the right-click menu: hide a provider, refresh interval, Black or
  System theme, launch at login, notices on or off, and a test notice that plays
  the real sequence for one of your own limits.
- A refresh button on each card for a single provider.

### Security and privacy

- Only the short-lived access token each tool has already stored is read.
  Refresh tokens are never read, and The Ledge never refreshes a token itself,
  so it cannot sign you out of anything.
- Requests go only to each vendor's own usage endpoint. There is no telemetry
  and nothing is sent anywhere else.
- Text that comes back from a vendor is always rendered as text, never as
  markup, and is length-limited before it reaches a card.

### Behaviour worth knowing

- The panel appears as soon as the first tool answers, so a slow or unreachable
  vendor never holds up the others. A vendor that cannot be reached says so
  instead of showing a blank ring.
- After a rate limit, The Ledge waits as long as the server asks, separately for
  each call, and remembers that across restarts.
- Usage refreshes within seconds of the computer waking from sleep.
- A provider you hide is not polled at all.

### Known limitations

- Cursor has not been checked against a live account yet. It is built from how
  Cursor's own dashboard and community tools read usage, and is covered by
  tests, but treat its numbers as unconfirmed.
- The installer is not code-signed, so SmartScreen warns on first run.
- Windows only, x64.
