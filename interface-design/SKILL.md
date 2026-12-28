---
name: interface-design
version: "1.2"
description: Designs or reviews a user interface (a page, screen, view or component, on a phone or a larger screen) using rules that rest on a measured study or a standard with a measurable criterion, and a few principles from named design canon (lead first, keep the user's place, follow the web's idioms and then the site's own) labelled as canon, each with a check two reviewers would score the same; covers touch targets, selection without hover, reflow, text size, contrast, light or dark background and response time, and lists common design claims examined and excluded; use when laying out or reviewing an interface or asked for design principles or mobile practice; not for what a chart encodes or whether its rows fit a phone screen (use data-visualization) or interface wording (use plain-language).
---

# Skill: Interface Design

## When Not to Use

- When the question is what a chart shows, which form, channel, scale or colour scheme encodes the data, or whether a pattern is real: use `data-visualization`; this skill sets the touch, reflow, text and timing rules its views must also pass
- When the task is the wording of labels, messages or help text: use `plain-language`
- When the task is the code that implements the interface: use `swe` for the design and `tdd` for its tests, with this skill's checks as the acceptance criteria
- When the task is to argue for a design or persuade stakeholders: use `strategic-persuasion`
- When the user asks for a full accessibility conformance audit: this skill applies only the WCAG criteria in Section 2; audit the rest of WCAG against the standard itself
- When the request is a visual style (a brand, a mood, a colour palette for decoration): no measured rule settles taste; apply the brand and run the checks in Sections 2 and 3 against the result

---

## Interaction Protocol

**Before starting**, answer from the request, the interface and the repository; ask the user only what remains, in one batched message:

1. Which screens or components are in scope, and which tasks the user performs on each?
2. Which devices and input: touch, mouse, keyboard, screen reader? Name the narrowest width that must work.
3. Is there an existing design system or brand whose values the checks must be run against?
4. For a review: is the interface built (measure it) or a mock-up (measure the mock-up at its stated scale)?
5. What is each page for: the one thing it tells the reader, or the one task it serves? Principle 1 needs this written as one sentence per page before layout; when the user cannot say, propose the sentence and have them confirm it.

When the user cannot be asked, state each assumption taken and proceed. Assume no data or bandwidth budget and modern phone screens unless the user names a constraint; the limits that remain on a phone are the finger, the hand and the width.

**Output style**:

- For each rule or principle, give the result as pass, fail or not applicable, with the measurement taken (a size in CSS pixels, a ratio, a time in milliseconds)
- Give each fail its location and the change that would make it pass
- Label each principle result from Section 3 as canon, so it is never read as a measured result
- When a design question has no rule in Section 2 and no principle in Section 3, say so in one line and route it to the reader test in Section 5; never fill the gap with a principle from outside Section 3

---

## Inputs and Outputs

**Input**: An interface (built, or a mock-up at known scale) or a description of one to design, its users' tasks, and the target devices  
**Output**: For design, the rule results the design must meet and the layout that meets them; for review, a table of rule or principle, result, measurement and fix, plus the reader-test result for any question no rule covers  
**Composability**: Run alongside `data-visualization` for any screen that holds charts (that skill links its touch and timing rules here); build with `swe` and test with `tdd`, using each check as a test; write interface text with `plain-language`; judge a review's verdict with the Verdict Rule in `feedback`; send each failed check that cannot be fixed now to `backlog-manager` as an item

---

## 1. Admit a Rule Only on Evidence

A rule enters Section 2 only when all three hold:

1. **Evidence**: a controlled experiment or instrumented field data reports a measured effect, or a published standard states a measurable criterion. Expert opinion, a practitioner's principle and a case study without measurement do not count.
2. **Condition**: the rule states the condition the effect was measured under (device, task, population) so a reader can judge whether it transfers.
3. **Check**: the rule has a test that two reviewers working apart would score the same: a measurement against a number, or a yes or no against a named list.

A claim that fails any of the three goes to Section 4 with the reason, not into the rules, unless it meets the principles test in Section 3. When a project's own design system sets a stricter value than a rule here, use the stricter value; when it sets a looser one, the rule here wins and the conflict is reported.

Measure in CSS pixels, never device pixels. Convert physical sizes on phones at about 0.16 mm per CSS pixel (Android's density-independent pixel is 1/160 inch; an iOS point is about 1/163 inch). Re-measure on the target device when the margin is under 10 per cent. Where a source measured in screen pixels on a desktop monitor, convert through its stated millimetres, not its pixel count.

Terms used in the checks: a **theme** is each colour scheme the page offers (a system light or dark preference it responds to, or its own switch); a page that sets no background is read against white; the **narrowest width** is the narrowest the user names, or 320 CSS pixels when none is named; a **target** is the smallest region one tap selects (on a canvas, the row or cell a tap selects, not the whole canvas); the **slowest target device** is the slowest the user names, or, when none is named, the test browser with its CPU throttled six times, reported as a proxy.

---

## 2. Rules

| # | Rule | Evidence and condition | Check |
|---|---|---|---|
| 1 | Give every touch target a hit area of at least 60 by 60 CSS pixels (about 9.6 mm). The visible mark may be smaller; the hit area extends around it without overlapping another target's. Links inside running text are exempt, as in WCAG 2.2, 2.5.8; no study reviewed here measured them. | One-handed thumb use on a phone: error rates stopped falling at 9.6 mm for single taps and 7.7 mm for taps in sequence, and the authors recommend 9.2 to 9.6 mm, measured as the side of a square target with 20 participants on a 2006 handheld (Parhi, Karlson & Bederson, 2006). In 120 million taps from 91,731 installs of a game, error rose sharply below 15 mm and passed 40 per cent below 8 mm, measured as the diameter of a round target (Henze, Rukzio & Boll, 2011). The rule takes Parhi's untimed laboratory value because Henze's players tapped under time pressure, which the authors say raised their error rates; under time pressure, larger targets keep reducing error up to 15 mm. | Measure each target's hit area in CSS pixels at the narrowest supported width. Fail any side under 60. |
| 2 | Make targets that sit at a screen edge about 18 CSS pixels (3 mm) larger than Rule 1, or move them inward. | In the same field data, error for targets under 12 mm was 31.7 per cent at the screen border and 17.6 per cent in the centre on one device, a gap equal to enlarging a target from 8 to 11 mm (Henze, Rukzio & Boll, 2011). Measured on targets under 12 mm; the rule carries the 3 mm gap to larger targets without a measurement at that size. | List targets whose hit area overlaps the outer tenth of the screen's width or height, on all four sides, with the page scrolled to show the target (the tenth matches the study's 10 by 10 grid, but is a convention: the paper does not define a border band). Fail any whose hit-area width and height are not both at least 78 CSS pixels. |
| 3 | When items are too dense for Rule 1 (chart marks, long compact lists), select by touch-drag-lift: the finger moves a selection, a readout shows the selected item outside the area under the finger, and lifting commits it. Also make every item in the region selectable with a single pointer and no drag, such as previous and next controls, or a list of the items, that meet Rule 1. Start the drag so a vertical swipe still scrolls the page (Principle 3). | Finger touch on small targets fails mainly through occlusion and an ambiguous contact point; a callout showing a copy of the area under the finger, with a pointer, plus lift-off selection cut error on small targets far below plain touch, though 4 to 14 per cent error remained at the smallest sizes (Vogel & Baudisch, 2007). Measured with a pen-computer interface on small targets, not chart marks. WCAG 2.2, 2.5.7 Dragging Movements (Level AA): any function operated by dragging can also be done with a single pointer without dragging, unless dragging is essential or the browser provides it unmodified. | Check that a drag-and-lift path exists for the dense region; a tap path alone does not meet this part. Check that controls or a list meeting Rule 1 select every item in the region by taps or clicks, with no drag and without tapping the dense marks (count the items offered against the items in the region; for previous and next, step from first to last); fail if any item is missing. On the device, try to select, by drag-and-lift, the smallest and the most crowded item 10 times each and record the misses. Fail if any item cannot be reached at all, or if any part of the readout lies within 30 CSS pixels of the contact point while dragging (half of Rule 1's 60, a convention). |
| 4 | Never put content or actions only on hover. Every hover state is also reachable by tap and by keyboard, and content shown on hover or focus can be dismissed and stays while the pointer is over it. | Touch screens have no hover state. WCAG 2.2: 2.1.1 Keyboard (Level A), 1.4.13 Content on Hover or Focus (Level AA). | List every hover handler and title tooltip, and every value each one shows. Fail any value that a tap path or a keyboard path cannot reach. |
| 5 | Make each page work at 320 CSS pixels wide without horizontal scrolling, except content that needs two dimensions to mean anything (a data table, a chart, a map), which may scroll inside its own frame. | WCAG 2.2, 1.4.10 Reflow (Level AA). | Render at 320 CSS pixels wide. Fail any page-level horizontal scroll or clipped content outside a two-dimensional frame. |
| 6 | Never set body text smaller than the platform default (16 CSS pixels on the web), and let it follow the user's text-size setting. | In 104 readers on a 17-inch desktop screen, comprehension was lower at 10 and 12 points than at 18 points (24 pixels there), and fixation durations fell as size rose (Rello, Pielot & Marcos, 2016). 16 CSS pixels is 12 points, a size that study found worse, so the floor is the platform and WCAG convention, not an evidenced value; no study reviewed here measured body size on phones. WCAG 2.2, 1.4.4 Resize Text (Level AA). | Measure computed body font size; fail under the platform default. Set the browser's text-only zoom (or the system text size) to 200 per cent at the narrowest width; fail any lost, clipped or overlapping content, or page-level horizontal scroll. |
| 7 | Give text a contrast ratio of at least 4.5:1 (3:1 for text at least 24 CSS pixels, or 18.66 bold), and controls and graphics needed to use the page at least 3:1 against adjacent colours. Graphics needed to use the page are every mark that encodes data (including the lightest step of a colour scale) and every control's visible boundary or fill. | WCAG 2.2, 1.4.3 Contrast (Minimum) and 1.4.11 Non-text Contrast (Level AA). | Compute each foreground and background pair with the WCAG formula, in every theme. Fail any under its threshold. |
| 8 | When the user has expressed no preference, show body text as dark text on a light background; a dark theme may follow the system setting or a switch, and each theme passes Rule 7. | Proofreading was more accurate with dark text on a light background than the reverse, for younger and older adults (Piepenbrock, Mayr, Mund & Buchner, 2013). Words were recognised in briefer glances in black on white than white on black (mean thresholds 85.3 against 119.4 ms, in dim light; Dobres et al., 2016). Both measured on desktop displays, with proofreading and glance tasks, not long reading. | Open the page with the system set to light appearance and no site preference stored. Fail if body text is light on dark. |
| 9 | Keep the response to exploratory interactions (filter, brush, pan, zoom, select) under 500 ms on the slowest target device. | Adding 500 ms to each interaction's baseline (totals of 520 to 1,500 ms) reduced interaction, data coverage and the rate of observations and hypotheses in exploratory analysis with 16 analysts, and the effect carried over to later low-latency sessions (Liu & Heer, 2014). The study measured added delay, not a total-time threshold; 500 ms total is a convention set below every condition where harm was seen. | Time input to finished render for each such interaction, 20 runs each, on the slowest target device. Fail if more than one run of the 20 reaches 500 ms (the run count is a measurement convention, not evidence). |

---

## 3. Principles from Design Canon

These principles catch failures no measured rule does. They come from named design canon, not measurement, and are labelled canon so no reader takes them for Section 2 rules.

A principle enters this section only when all three hold:

1. **Source**: a published design canon states it, named by author, title and year: a heuristic set, a design text, a government or platform style guide, or a usability body's published guidance. One practitioner's opinion post or a design trend does not count.
2. **Check**: it has a test two reviewers working apart would score the same: a yes or no against a named list, or a stated trial and its result.
3. **No conflict**: it contradicts no rule in Section 2. Where a principle and a rule pull apart, the rule wins and the conflict is reported.

A failed principle check blocks a pass as a failed rule does. When measured evidence for a principle is found, move it to Section 2 as a rule with that evidence.

| # | Principle | Canon source | Check |
|---|---|---|---|
| P1 | Don't bury the lead. Before laying out a page, write one sentence saying what it is for: the one thing it tells the reader, or the one task it serves. Put that first: the first screen, before any scroll or tap, states the finding in words, or holds the control that starts the task. Detail and method follow. | The inverted pyramid: the most important idea comes first (Australian Government Style Manual, 2024); carried to web pages as the conclusion first (Schade, 2018). | Both reviewers score against one purpose sentence, fixed before either opens the page. The sentence names a subject and a figure or verdict; for a task page or an exploration page, the task's verb and object and the control that starts it. Fail if there is no sentence, or it lacks those parts. Render in a viewport (browser bars excluded) at the narrowest width and 568 CSS pixels tall (a 320-wide phone's screen), or the shortest height the user names, with first-visit overlays showing and nothing scrolled or tapped. For a finding page, pass only if text the page renders (not text inside an image), wholly inside that viewport and not covered by an overlay, states the subject and the same figure or verdict word as the sentence. For a task or exploration page, pass only if the starting control's hit area lies wholly inside that viewport, uncovered, instead. A title that names only the topic (such as "Shows by year") does not state them. |
| P2 | Don't let the user lose their place. Show the current state wherever it applies: a selected item is marked in every view that shows it, not only in a readout or detail panel. | Visibility of system status: the design always keeps users informed about what is going on (Nielsen, 1994, heuristic 1). | A view is each chart, list, table or map anywhere on the page, open or scrolled, that draws the selected item as its own mark or row; a readout or detail panel is not a view. Select an item; fail any view that does not mark it by an added outline or fill, a shape change, a label, or a size change of at least 1.5 times. Fail an added outline or fill under 3:1 against adjacent colours and the unselected marks (Rule 7). Dimming the other marks is not the mark, and dimmed marks still meet Rule 7. Mark the check not applicable on a page with no selection. |
| P3 | Follow the web's idioms, then the site's own. Leave the browser's and the platform's behaviours working: page scroll, back, pinch zoom and links. A custom gesture takes only a movement the page does not otherwise need. Do the same job the same way on every page. | Consistency and standards: be consistent within the product and follow industry conventions (Nielsen, 1994, heuristic 4, in its 2020 wording). Links: below the table. Breaking or slowing down the back button is the first of Nielsen's top 10 web design mistakes of 1999 (Nielsen, 1999). | On a touch device at the narrowest width: An interactive region is each chart, map, calendar, carousel, inner scroller or other element with its own touch or pointer handling, other than a plain button or link; a list of plain links or form fields is one region. (a) Skip if the page does not scroll. Otherwise swipe 150 CSS pixels straight up, moving within 100 ms of the touch, from the centre of every interactive region; fail if nothing scrolls, or if the swipe selects or drags. A browser-native scroller, on one axis or two, passes if, at its end, a further swipe scrolls the page within 3 swipes. A region that pans by script (a map, a large canvas) passes only if a one-finger vertical swipe scrolls the page, its own panning taking two fingers or a tap to activate it first. A drag-and-lift region (Rule 3) passes when its drag starts only after a press held for the platform's long-press time, or takes only horizontal movement while vertical movement still scrolls the page. (b) Arrive from another page. For each kind of state change the page offers (filter, sort, page, tab, selection), make three changes of that kind, noting the address and the state after each, then press back once; pass only if the page shows the state before the last change with its matching address, or leaves to the page visited before this one. (c) Fail a viewport setting that disables scaling or caps it below 2 times. Pinch on body text; fail if the page does not zoom. Pinch on each interactive region; pass only if the page or the region's content changes scale. (d) to (f): below. |

**Principle 3 on the web, checks (d) to (f).** Write down the kinds of thing the site is about, then link them, then choose controls. Score the pages in scope together; given one, add its site's linked pages.

- **(d) Things.** List each such thing the pages name, count or compare, its written forms (abbreviation, date) and main address. Open each. Fail a thing with no address, unless the site states why; a page that does not say which thing it is; and a thing that links reach at two addresses, unless each link to the second is worded as another view.
- **(e) Links.** Things that can be linked to are linked to. Fail a thing's name printed as plain text, except on its own page or inside another control (a link elsewhere on the page is no excuse), a link whose words name something other than its target, and an outside source the page relies on without a link. A repeat in one passage is the author's judgement.
- **(f) Controls.** List every control by the job it does. Going to a known thing or page is a link, openable in a new tab; choosing or searching ends at an address that reopens the result. A button acts on something or changes the current view. Fail a control of the wrong kind, and a move to another thing that the address, the content and back do not all follow (filter, sort, paging, tab and in-view selection: use (b)). Then, in apps too, compare the entries for each job: fail a different element, label pattern or position between pages; visible words that do not say what the control does (an arrow, alone or with a date); and a previous or next link without the standard's relation.

Sources: Berners-Lee (2006), things and addresses; Fielding (2008), links and forms; HTML Standard, elements used as intended; WCAG 2.2, 3.2.4 (Level AA), same function identified the same way; Krug (2014), links that identify their target.

---

## 4. Examined and Excluded

These claims are common in design guidance. Each was checked and left out of Sections 2 and 3 for the reason given. Do not apply them as rules; cite this list when one is proposed.

| Claim | Reason excluded |
|---|---|
| Three-click rule: users quit if content takes more than three clicks | A practitioner study of 44 users over 620 tasks found no link between clicks and task success, and no rise in satisfaction with fewer clicks (Porter, 2003). The evidence contradicts it. |
| Dyslexia-specific fonts improve reading for dyslexic readers | A meta-analysis of 15 studies of dyslexic children (N = 688) found no consistent or reliable effect on reading speed or accuracy, g = −0.04, 95 per cent interval −0.15 to 0.07 (Azzarello et al., 2026). The evidence does not support it for children; adults were not separately tested. |
| Hidden navigation (a menu icon) always hurts mobile use | In one study, navigation was used by 89 per cent of phone users on a site that combined visible and hidden navigation and by 44 and 56 per cent on two sites with hidden navigation only, but the sites differed in content and design, so the menu's own effect is not isolated (Nielsen Norman Group, 2016). Measured but confounded; no check follows. |
| A thumb-zone map says where controls go | A kinematic model predicts the thumb's reachable area from device size, hand size and grip (Bergstrom-Lehtovirta & Oulasvirta, 2014); the area moves with each, so no single map or check applies to every user. |
| An action (select, deselect, filter, or back from a linked page) keeps the reader's scroll position and open sections | No canon source checked states it: heuristic 1 covers showing the current state, not keeping the scroll place, and the back-button source covers Back working, not what it restores. Candidates not yet read: platform interface guidelines on restoring state; Cooper et al., *About Face* (2014). Kept out of Section 3 until a source that states it is read. |
| Broad, shallow menus are always better | A balanced structure beat both the deepest and the broadest, shallowest structure in a search study (Larson & Czerwinski, 1998); the best breadth depends on the item set, so no general number follows. |

To add a claim to Section 2, find evidence that meets all three tests in Section 1 and add the row with its source.

---

## 5. Review and Design

**To review**:

1. Run every check in Sections 2 and 3 against each screen in scope, at the narrowest supported width and in every theme. Run Principle 3 (d) to (f) once, across all the screens together.
2. Record each result as pass, fail or not applicable, with the measurement. A check not run is pending, never passed.
3. For each question the rules do not settle (does this layout let users find X), run a reader test: give at least one person who did not build it one task from the Interaction Protocol and observe, without help, whether they complete it. Record the task and the outcome.
4. Give a verdict under the Verdict Rule in `feedback`: any failed rule or principle blocks a pass.

**To design**: write each page's purpose sentence (Principle 1) and take the rules and principles as constraints before layout. Size targets by Rules 1 and 2 first, then fit content to the narrowest width by Rule 5; where the content cannot fit at those sizes, reduce what is shown at once (filter, group, page) or switch dense regions to the selection method in Rule 3, started so the page still scrolls (Principle 3), rather than shrinking targets.

---

## Sources

- Australian Government (2024). Inverted pyramid structure. *Style Manual*.
- Azzarello, C., Paek, S. H., Hodge, C., Jameson, M., & Lewis, J. (2026). Does font improve reading in dyslexic children? A meta-analysis. *Annals of Dyslexia*.
- Berners-Lee, T. (2006). Linked Data. *Design Issues*, W3C.
- Bergstrom-Lehtovirta, J., & Oulasvirta, A. (2014). Modeling the functional area of the thumb on mobile touchscreen surfaces. *Proceedings of CHI 2014*.
- Dobres, J., Chahine, N., Reimer, B., Gould, D., Mehler, B., & Coughlin, J. F. (2016). Utilising psychophysical techniques to investigate the effects of age, typeface design, size and display polarity on glance legibility. *Ergonomics*, 59(10).
- Fielding, R. T. (2008). REST APIs must be hypertext-driven. *Untangled*.
- Henze, N., Rukzio, E., & Boll, S. (2011). 100,000,000 taps: Analysis and improvement of touch performance in the large. *Proceedings of MobileHCI 2011*.
- Krug, S. (2014). *Don't Make Me Think, Revisited* (chapter 4).
- Larson, K., & Czerwinski, M. (1998). Web page design: Implications of memory, structure and scent for information retrieval. *Proceedings of CHI 1998*.
- Liu, Z., & Heer, J. (2014). The effects of interactive latency on exploratory visual analysis. *IEEE Transactions on Visualization and Computer Graphics*, 20(12).
- Nielsen, J. (1994). 10 usability heuristics for user interface design. Nielsen Norman Group (wording updated 2020).
- Nielsen, J. (1999). The top 10 web design mistakes of 1999. Alertbox, Nielsen Norman Group.
- Nielsen Norman Group (2016). Hamburger menus and hidden navigation hurt UX metrics. Study of 179 users on six sites.
- Parhi, P., Karlson, A. K., & Bederson, B. B. (2006). Target size study for one-handed thumb use on small touchscreen devices. *Proceedings of MobileHCI 2006*.
- Piepenbrock, C., Mayr, S., Mund, I., & Buchner, A. (2013). Positive display polarity is advantageous for both younger and older adults. *Ergonomics*, 56(7).
- Porter, J. (2003). Testing the three-click rule. User Interface Engineering.
- Rello, L., Pielot, M., & Marcos, M.-C. (2016). Make it big! The effect of font size and line spacing on online readability. *Proceedings of CHI 2016*.
- Schade, A. (2018). Inverted pyramid: Writing for comprehension. Nielsen Norman Group.
- Vogel, D., & Baudisch, P. (2007). Shift: A technique for operating pen-based interfaces using touch. *Proceedings of CHI 2007*.
- W3C (2023). *Web Content Accessibility Guidelines (WCAG) 2.2*.
- WHATWG. *HTML Standard*, sections 3.2 and 4.6.

---

## Failure Modes

- Citing a principle, a practitioner's guideline or a well-known name as the basis for a rule when no measurement backs it
- Applying a rule outside the condition it was measured under without saying so, such as a desktop reading result carried to a phone
- Reporting a rule as passed by eye, without the measurement its check names
- Assuming a phone has a data or bandwidth budget the user did not name, and cutting content for it
- Treating a WCAG floor (such as its 24 by 24 pixel target minimum) as the performance target, when the measured error rates call for more
- Checking only one theme or only the widest layout
- Checking only the links a page has, or one page at a time, so plain-text names and controls built two ways go unseen
