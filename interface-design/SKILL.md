---
name: interface-design
version: "1.1"
description: Designs or reviews a user interface (a page, screen, view or component, on a phone or a larger screen) using only rules that rest on a measured study or a standard with a measurable criterion, each with a check two reviewers would score the same; covers touch targets, selection without hover, reflow, text size, contrast, light or dark background and response time, and lists common design claims examined and excluded; use when laying out or reviewing an interface or asked for design principles or mobile practice; not for what a chart encodes or whether its rows fit a phone screen (use data-visualization) or interface wording (use plain-language).
---

# Skill: Interface Design

## When Not to Use

- When the question is what a chart shows, which form, channel, scale or colour scheme encodes the data, or whether a pattern is real: use `data-visualization`; this skill sets the touch, reflow, text and timing rules its views must also pass
- When the task is the wording of labels, messages or help text: use `plain-language`
- When the task is the code that implements the interface: use `swe` for the design and `tdd` for its tests, with this skill's checks as the acceptance criteria
- When the task is to argue for a design or persuade stakeholders: use `strategic-persuasion`
- When the user asks for a full accessibility conformance audit: this skill applies only the WCAG criteria in Section 2; audit the rest of WCAG against the standard itself
- When the request is a visual style (a brand, a mood, a colour palette for decoration): no measured rule settles taste; apply the brand and run the checks in Section 2 against the result

---

## Interaction Protocol

**Before starting**, answer from the request, the interface and the repository; ask the user only what remains, in one batched message:

1. Which screens or components are in scope, and which tasks the user performs on each?
2. Which devices and input: touch, mouse, keyboard, screen reader? Name the narrowest width that must work.
3. Is there an existing design system or brand whose values the checks must be run against?
4. For a review: is the interface built (measure it) or a mock-up (measure the mock-up at its stated scale)?

When the user cannot be asked, state each assumption taken and proceed. Assume no data or bandwidth budget and modern phone screens unless the user names a constraint; the limits that remain on a phone are the finger, the hand and the width.

**Output style**:

- For each rule, give the result as pass, fail or not applicable, with the measurement taken (a size in CSS pixels, a ratio, a time in milliseconds)
- Give each fail its location and the change that would make it pass
- When a design question has no rule in Section 2, say so in one line and route it to the reader test in Section 4; never fill the gap with an unmeasured principle

---

## Inputs and Outputs

**Input**: An interface (built, or a mock-up at known scale) or a description of one to design, its users' tasks, and the target devices  
**Output**: For design, the rule results the design must meet and the layout that meets them; for review, a table of rule, result, measurement and fix, plus the reader-test result for any question no rule covers  
**Composability**: Run alongside `data-visualization` for any screen that holds charts (that skill links its touch and timing rules here); build with `swe` and test with `tdd`, using each check as a test; write interface text with `plain-language`; judge a review's verdict with the Verdict Rule in `feedback`; send each failed check that cannot be fixed now to `backlog-manager` as an item

---

## 1. Admit a Rule Only on Evidence

A rule enters Section 2 only when all three hold:

1. **Evidence**: a controlled experiment or instrumented field data reports a measured effect, or a published standard states a measurable criterion. Expert opinion, a practitioner's principle and a case study without measurement do not count.
2. **Condition**: the rule states the condition the effect was measured under (device, task, population) so a reader can judge whether it transfers.
3. **Check**: the rule has a test that two reviewers working apart would score the same: a measurement against a number, or a yes or no against a named list.

A claim that fails any of the three goes to Section 3 with the reason, not into the rules. When a project's own design system sets a stricter value than a rule here, use the stricter value; when it sets a looser one, the rule here wins and the conflict is reported.

Measure in CSS pixels, never device pixels. Convert physical sizes on phones at about 0.16 mm per CSS pixel (Android's density-independent pixel is 1/160 inch; an iOS point is about 1/163 inch). Re-measure on the target device when the margin is under 10 per cent. Where a source measured in screen pixels on a desktop monitor, convert through its stated millimetres, not its pixel count.

Terms used in the checks: a **theme** is each colour scheme the page offers (a system light or dark preference it responds to, or its own switch); a page that sets no background is read against white; the **narrowest width** is the narrowest the user names, or 320 CSS pixels when none is named; a **target** is the smallest region one tap selects (on a canvas, the row or cell a tap selects, not the whole canvas); the **slowest target device** is the slowest the user names, or, when none is named, the test browser with its CPU throttled six times, reported as a proxy.

---

## 2. Rules

| # | Rule | Evidence and condition | Check |
|---|---|---|---|
| 1 | Give every touch target a hit area of at least 60 by 60 CSS pixels (about 9.6 mm). The visible mark may be smaller; the hit area extends around it without overlapping another target's. Links inside running text are exempt, as in WCAG 2.2, 2.5.8; no study reviewed here measured them. | One-handed thumb use on a phone: error rates stopped falling at 9.6 mm for single taps and 7.7 mm for taps in sequence, and the authors recommend 9.2 to 9.6 mm, measured as the side of a square target with 20 participants on a 2006 handheld (Parhi, Karlson & Bederson, 2006). In 120 million taps from 91,731 installs of a game, error rose sharply below 15 mm and passed 40 per cent below 8 mm, measured as the diameter of a round target (Henze, Rukzio & Boll, 2011). The rule takes Parhi's untimed laboratory value because Henze's players tapped under time pressure, which the authors say raised their error rates; under time pressure, larger targets keep reducing error up to 15 mm. | Measure each target's hit area in CSS pixels at the narrowest supported width. Fail any side under 60. |
| 2 | Make targets that sit at a screen edge about 18 CSS pixels (3 mm) larger than Rule 1, or move them inward. | In the same field data, error for targets under 12 mm was 31.7 per cent at the screen border and 17.6 per cent in the centre on one device, a gap equal to enlarging a target from 8 to 11 mm (Henze, Rukzio & Boll, 2011). Measured on targets under 12 mm; the rule carries the 3 mm gap to larger targets without a measurement at that size. | List targets whose hit area overlaps the outer tenth of the screen's width or height, on all four sides, with the page scrolled to show the target (the tenth matches the study's 10 by 10 grid, but is a convention: the paper does not define a border band). Fail any whose hit-area width and height are not both at least 78 CSS pixels. |
| 3 | When items are too dense for Rule 1 (chart marks, long compact lists), select by touch-drag-lift: the finger moves a selection, a readout shows the selected item outside the area under the finger, and lifting commits it. Also make every item in the region selectable with a single pointer and no drag, such as previous and next controls, or a list of the items, that meet Rule 1. | Finger touch on small targets fails mainly through occlusion and an ambiguous contact point; a callout showing a copy of the area under the finger, with a pointer, plus lift-off selection cut error on small targets far below plain touch, though 4 to 14 per cent error remained at the smallest sizes (Vogel & Baudisch, 2007). Measured with a pen-computer interface on small targets, not chart marks. WCAG 2.2, 2.5.7 Dragging Movements (Level AA): any function operated by dragging can also be done with a single pointer without dragging, unless dragging is essential or the browser provides it unmodified. | Check that a drag-and-lift path exists for the dense region; a tap path alone does not meet this part. Check that controls or a list meeting Rule 1 select every item in the region by taps or clicks, with no drag and without tapping the dense marks (count the items offered against the items in the region; for previous and next, step from first to last); fail if any item is missing. On the device, try to select, by drag-and-lift, the smallest and the most crowded item 10 times each and record the misses. Fail if any item cannot be reached at all, or if any part of the readout lies within 30 CSS pixels of the contact point while dragging (half of Rule 1's 60, a convention). |
| 4 | Never put content or actions only on hover. Every hover state is also reachable by tap and by keyboard, and content shown on hover or focus can be dismissed and stays while the pointer is over it. | Touch screens have no hover state. WCAG 2.2: 2.1.1 Keyboard (Level A), 1.4.13 Content on Hover or Focus (Level AA). | List every hover handler and title tooltip, and every value each one shows. Fail any value that a tap path or a keyboard path cannot reach. |
| 5 | Make each page work at 320 CSS pixels wide without horizontal scrolling, except content that needs two dimensions to mean anything (a data table, a chart, a map), which may scroll inside its own frame. | WCAG 2.2, 1.4.10 Reflow (Level AA). | Render at 320 CSS pixels wide. Fail any page-level horizontal scroll or clipped content outside a two-dimensional frame. |
| 6 | Never set body text smaller than the platform default (16 CSS pixels on the web), and let it follow the user's text-size setting. | In 104 readers on a 17-inch desktop screen, comprehension was lower at 10 and 12 points than at 18 points (24 pixels there), and fixation durations fell as size rose (Rello, Pielot & Marcos, 2016). 16 CSS pixels is 12 points, a size that study found worse, so the floor is the platform and WCAG convention, not an evidenced value; no study reviewed here measured body size on phones. WCAG 2.2, 1.4.4 Resize Text (Level AA). | Measure computed body font size; fail under the platform default. Set the browser's text-only zoom (or the system text size) to 200 per cent at the narrowest width; fail any lost, clipped or overlapping content, or page-level horizontal scroll. |
| 7 | Give text a contrast ratio of at least 4.5:1 (3:1 for text at least 24 CSS pixels, or 18.66 bold), and controls and graphics needed to use the page at least 3:1 against adjacent colours. Graphics needed to use the page are every mark that encodes data (including the lightest step of a colour scale) and every control's visible boundary or fill. | WCAG 2.2, 1.4.3 Contrast (Minimum) and 1.4.11 Non-text Contrast (Level AA). | Compute each foreground and background pair with the WCAG formula, in every theme. Fail any under its threshold. |
| 8 | When the user has expressed no preference, show body text as dark text on a light background; a dark theme may follow the system setting or a switch, and each theme passes Rule 7. | Proofreading was more accurate with dark text on a light background than the reverse, for younger and older adults (Piepenbrock, Mayr, Mund & Buchner, 2013). Words were recognised in briefer glances in black on white than white on black (mean thresholds 85.3 against 119.4 ms, in dim light; Dobres et al., 2016). Both measured on desktop displays, with proofreading and glance tasks, not long reading. | Open the page with the system set to light appearance and no site preference stored. Fail if body text is light on dark. |
| 9 | Keep the response to exploratory interactions (filter, brush, pan, zoom, select) under 500 ms on the slowest target device. | Adding 500 ms to each interaction's baseline (totals of 520 to 1,500 ms) reduced interaction, data coverage and the rate of observations and hypotheses in exploratory analysis with 16 analysts, and the effect carried over to later low-latency sessions (Liu & Heer, 2014). The study measured added delay, not a total-time threshold; 500 ms total is a convention set below every condition where harm was seen. | Time input to finished render for each such interaction, 20 runs each, on the slowest target device. Fail if more than one run of the 20 reaches 500 ms (the run count is a measurement convention, not evidence). |

---

## 3. Examined and Excluded

These claims are common in design guidance. Each was checked and left out of Section 2 for the reason given. Do not apply them as rules; cite this list when one is proposed.

| Claim | Reason excluded |
|---|---|
| Three-click rule: users quit if content takes more than three clicks | A practitioner study of 44 users over 620 tasks found no link between clicks and task success, and no rise in satisfaction with fewer clicks (Porter, 2003). The evidence contradicts it. |
| Dyslexia-specific fonts improve reading for dyslexic readers | A meta-analysis of 15 studies of dyslexic children (N = 688) found no consistent or reliable effect on reading speed or accuracy, g = −0.04, 95 per cent interval −0.15 to 0.07 (Azzarello et al., 2026). The evidence does not support it for children; adults were not separately tested. |
| Hidden navigation (a menu icon) always hurts mobile use | In one study, navigation was used by 89 per cent of phone users on a site that combined visible and hidden navigation and by 44 and 56 per cent on two sites with hidden navigation only, but the sites differed in content and design, so the menu's own effect is not isolated (Nielsen Norman Group, 2016). Measured but confounded; no check follows. |
| A thumb-zone map says where controls go | A kinematic model predicts the thumb's reachable area from device size, hand size and grip (Bergstrom-Lehtovirta & Oulasvirta, 2014); the area moves with each, so no single map or check applies to every user. |
| Broad, shallow menus are always better | A balanced structure beat both the deepest and the broadest, shallowest structure in a search study (Larson & Czerwinski, 1998); the best breadth depends on the item set, so no general number follows. |

To add a claim to Section 2, find evidence that meets all three tests in Section 1 and add the row with its source.

---

## 4. Review and Design

**To review**:

1. Run every check in Section 2 against each screen in scope, at the narrowest supported width and in every theme.
2. Record each result as pass, fail or not applicable, with the measurement. A check not run is pending, never passed.
3. For each question the rules do not settle (does this layout let users find X), run a reader test: give at least one person who did not build it one task from the Interaction Protocol and observe, without help, whether they complete it. Record the task and the outcome.
4. Give a verdict under the Verdict Rule in `feedback`: any failed rule blocks a pass.

**To design**: take the rules as constraints before layout. Size targets by Rules 1 and 2 first, then fit content to the narrowest width by Rule 5; where the content cannot fit at those sizes, reduce what is shown at once (filter, group, page) or switch dense regions to the selection method in Rule 3, rather than shrinking targets.

---

## Sources

- Azzarello, C., Paek, S. H., Hodge, C., Jameson, M., & Lewis, J. (2026). Does font improve reading in dyslexic children? A meta-analysis. *Annals of Dyslexia*.
- Bergstrom-Lehtovirta, J., & Oulasvirta, A. (2014). Modeling the functional area of the thumb on mobile touchscreen surfaces. *Proceedings of CHI 2014*.
- Dobres, J., Chahine, N., Reimer, B., Gould, D., Mehler, B., & Coughlin, J. F. (2016). Utilising psychophysical techniques to investigate the effects of age, typeface design, size and display polarity on glance legibility. *Ergonomics*, 59(10).
- Henze, N., Rukzio, E., & Boll, S. (2011). 100,000,000 taps: Analysis and improvement of touch performance in the large. *Proceedings of MobileHCI 2011*.
- Larson, K., & Czerwinski, M. (1998). Web page design: Implications of memory, structure and scent for information retrieval. *Proceedings of CHI 1998*.
- Liu, Z., & Heer, J. (2014). The effects of interactive latency on exploratory visual analysis. *IEEE Transactions on Visualization and Computer Graphics*, 20(12).
- Nielsen Norman Group (2016). Hamburger menus and hidden navigation hurt UX metrics. Study of 179 users on six sites.
- Parhi, P., Karlson, A. K., & Bederson, B. B. (2006). Target size study for one-handed thumb use on small touchscreen devices. *Proceedings of MobileHCI 2006*.
- Piepenbrock, C., Mayr, S., Mund, I., & Buchner, A. (2013). Positive display polarity is advantageous for both younger and older adults. *Ergonomics*, 56(7).
- Porter, J. (2003). Testing the three-click rule. User Interface Engineering.
- Rello, L., Pielot, M., & Marcos, M.-C. (2016). Make it big! The effect of font size and line spacing on online readability. *Proceedings of CHI 2016*.
- Vogel, D., & Baudisch, P. (2007). Shift: A technique for operating pen-based interfaces using touch. *Proceedings of CHI 2007*.
- W3C (2023). *Web Content Accessibility Guidelines (WCAG) 2.2*.

---

## Failure Modes

- Citing a principle, a practitioner's guideline or a well-known name as the basis for a rule when no measurement backs it
- Applying a rule outside the condition it was measured under without saying so, such as a desktop reading result carried to a phone
- Reporting a rule as passed by eye, without the measurement its check names
- Shrinking touch targets below Rule 1 to fit dense content, instead of reducing what is shown or switching to drag-and-lift selection
- Giving a dense region drag-and-lift selection with no way to select its items by tap or click alone
- Putting detail only in a hover tooltip on a page that phones will open
- Assuming a phone has a data or bandwidth budget the user did not name, and cutting content for it
- Treating a WCAG floor (such as its 24 by 24 pixel target minimum) as the performance target, when the measured error rates call for more
- Proposing an excluded claim from Section 3 as a rule, or filling a question no rule covers with an unmeasured principle instead of a reader test
- Checking only one theme or only the widest layout
