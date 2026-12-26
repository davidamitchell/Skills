---
name: data-visualization
version: "1.1"
description: Designs, builds or critiques a data visualization, starting from the reader's questions; reads the dataset as each kind of data it can be, picks forms by perceptual evidence, tests each pattern against a null model, and checks the built chart against its data and a fresh reader, including whether a dense view's rows fit a phone screen; use when asked what a dataset can show visually, how to explore or present data visually, to build a chart, dashboard or interactive view, or to review a chart's design; not for statistical analysis with no view, chart code quality (use code-review), or colour and styling alone.
---

# Skill: Data Visualization

## When Not to Use

- When the task is to establish a factual claim from sources, and a chart is at most an illustration: use `research`; return here when the claim needs a view of data
- When the diagram shows causal structure (stocks, flows, feedback loops) rather than measured data: use `system-model`
- When the diagram shows software structure (components, sequence, deployment) with no data encoded: use `swe` for the design and `technical-writer` for the documentation it sits in
- When the chart serves an argument and the open question is the argument itself: use `strategic-persuasion` for the argument, then this skill for each chart in it
- When the request is only to restyle a finished chart to a brand's colours and type: apply that design system directly; this skill sets only the rules a restyle must keep (colour encodes data, contrast, no colour-only meaning)
- When the task is to review the quality of chart code, not what the chart shows: use `code-review`
- When the question is the page around the charts (controls, navigation, text size, touch targets, response time): use `interface-design`; this skill applies its rules to chart marks and links to them rather than restating them

---

## Interaction Protocol

**Before starting**, answer from the request, the data and any existing views; ask the user only what remains, in one batched message:

1. Who reads it, and what must they be able to decide, find or learn from it?
2. Explore or explain: is the reader looking for questions they do not yet have, or receiving a finding already known?
3. What data exists: its unit of record, grain, size, period, how it is updated, and what is missing or disputed?
4. Where it will be read: static report, interactive page, phone, print, projected, or read aloud by assistive technology?
5. What does the reader already believe the data shows? A view that only confirms it is a weak test of it.
6. Do the records describe people? If so, who may see which level of detail, and what disclosure rule (minimum cell size, suppression) the data owner applies.

When the user cannot be asked (a one-shot request, an unattended run), state each unanswered question with the assumption taken, and proceed.

**Output style**:

- Give every design choice its reason: the question it answers and the evidence for the encoding
- Label every pattern reported as observed in the chart, tested against a null model, or conjecture (apply `speculation-control`)
- Set the mode per view, not per product: an explorer can hold explain views, and each follows its own mode's rules
- In explain mode, title each chart with its finding; in explore mode, title it with the question it answers
- Present the design record (Section 8) before any code; no narrative between its entries

---

## Inputs and Outputs

**Input**: A dataset or its description, the reader and their questions or purpose, the medium, and optionally an existing visualization to critique  
**Output**: A design record (questions, data readings, forms with reasons, null models, interaction, checks), and when asked, the built visualization with its checks passed; for a critique, findings with a verdict  
**Composability**: Use `research-question` to sharpen vague questions before Section 1; use `research` for context the data lacks; apply `speculation-control` to every reported pattern; run `interface-design` on every screen that holds the views; build with `swe` and test with `tdd`; review chart code with `code-review`; judge a critique with the Verdict Rule in `feedback`; use `plain-language` for titles and annotations read by non-specialists; send unanswered data gaps to `backlog-manager` as items

---

## 1. Start from Questions

Design follows the nested model (Munzner, 2009): the reader's situation, then the questions and data abstracted from it, then the visual encoding and interaction, then the algorithm that draws it. An error at an outer level cannot be fixed by an inner one: a well-drawn chart of the wrong question fails.

1. Write each question as a task the reader performs on the data: look up a value, compare, rank, find a trend, see a distribution, find correlation, find outliers, see part-to-whole, follow a sequence or flow, find structure (clusters, paths), or locate in space.
2. Name, for each question, the answer that would change what the reader does. A question with no such answer is curiosity; keep it only in explore mode.
3. In explore mode, generate questions from the data readings in Section 2 as well as from the reader; the reader's own list is where exploration starts, not where it ends.
4. Drop any planned view that answers no listed question.

---

## 2. Type the Data

1. Type each attribute (Stevens, 1946; Munzner, 2014): categorical (no order), ordered (rank without distance), quantitative (interval or ratio). Mark sequential, diverging (a meaningful midpoint) and cyclic (hour, weekday, season) quantities; each needs a different scale and colour scheme.
2. Type the dataset: table, network or tree, field (values over a continuous space), geometry, set or list, sequence.
3. Change the unit of analysis. Each kind of thing in the data (the items, the containers that hold them, the places, the periods, the agents, the observer) can be the row. List every candidate unit and the questions it opens; a view built only around the first unit named misses the rest.
4. Read the dataset as each kind of data it can be. The same records often fit several readings; each brings a field's methods and charts. Test the data against each row of this table:

| Reading | Fits when | Methods it brings | Forms it brings |
|---|---|---|---|
| Event sequences | records are ordered within a container | n-grams, transition (Markov) matrices, edit distance between sequences, motif search, sequence clustering | word trees, arc diagrams, aggregated flow (Sankey-style) views, transition matrices |
| Text corpus | items recur across containers like words across documents | collocation scores (lift, pointwise mutual information), TF-IDF and keyness, topic models, embeddings | keyness bars, stream graphs, embedding scatters |
| Network | items link by co-occurrence, transition or shared membership | community detection, centrality, shortest paths, matrix reordering | reordered adjacency matrices for dense graphs, node-link for sparse graphs where paths matter, chord diagrams |
| Population | items appear, persist and disappear over time | lifespans and survival curves, diversity (entropy), turnover between periods, rank-abundance, accumulation and rarefaction curves | lifelines, survival curves, rank-abundance plots, stacked area of cohorts |
| Information source | the next record is partly predictable | entropy, conditional entropy, surprisal of each record against its period | surprisal timelines, ranked outlier lists |
| Space-time points | records carry place and time | seasonality decomposition, trajectories, spatial clustering, rates per exposure | calendar heatmaps, small-multiple maps, space-time cubes, route lines |
| Observer against reference | one agent's records cover part of a reference set | coverage, accumulation curves, distance from covered to uncovered items | coverage overlays on every other view, ranked gap lists |
| Hierarchy | items nest in parents | aggregation by level | treemaps, icicles, indented trees |

5. Keep each reading that answers a question from Section 1 or raises a new one worth putting to the reader, and record each rejected reading with a one-line reason. Stop adding readings when the next one brings no method the kept ones lack.
6. List each field a kept question needs that the data lacks. For each, state the fix (derive, join, geocode, collect) or drop the question. Never draw a stand-in that looks like the missing field. Where a field exists but is ambiguous (a null that may mean lost or still open, a record with no clear owner), state the rule chosen and label the view with it.
7. Check aggregation before trusting a trend across groups: a trend in the whole can reverse within every subgroup (Simpson's paradox), a pattern across areas need not hold for the individuals in them (ecological fallacy), and area results change with the boundaries drawn (the modifiable areal unit problem). Show the subgroups or the alternative boundaries when the finding depends on them.

---

## 3. Choose the Form

Each rule here names its measured evidence, follows from the definition of the encoding, or is marked as a heuristic: a convention with no measured result behind it, kept until a reader test shows a better choice.

1. **Expressiveness** (Mackinlay, 1986): encode only what is in the data. Never put a categorical attribute on an ordered channel (a colour ramp, a size), and never imply a link or order the data does not hold.
2. **Effectiveness**: put the attribute that matters most to the question on the most accurate channel. For quantities the ranking, from most to least accurate, is position on a common scale, position on unaligned scales, then length, direction and angle at one level, then area, then volume and curvature, then shading or colour saturation (Cleveland & McGill, 1984; replicated by Heer & Bostock, 2010). For categories it is spatial grouping, then hue, then shape (Munzner, 2014).
3. Pick the form from the task:

| Task | Default form | Use instead when |
|---|---|---|
| Compare or rank values | sorted bar or dot plot | a slope chart, when comparing two states of the same items |
| Trend over time | line | bars, when periods are discrete and few |
| Distribution | histogram, strip or beeswarm, empirical cumulative distribution | box plot, only when comparing many groups and the shape is already known to be simple |
| Correlation | scatter plot | binned or hexbin density, when marks overlap |
| Part of a whole | stacked bar | a pie, only when part against whole is the entire question and the parts are few enough to label (heuristic) |
| Many series | small multiples, which were faster than a shared space when compared points lay far apart, with no difference in correctness (Javed, McDonnel & Elmqvist, 2010) | overlay, when the comparison is between nearby points of a few series, where a shared space was faster in the same study; horizon charts when height is scarce |
| Sequence or flow | flow diagram, transition matrix | word tree, when one item is the pivot |
| Network structure | reordered adjacency matrix | node-link, when the graph is sparse and paths are the question |
| Geography | symbol map of counts, choropleth of rates | a cartogram or tile map, when region area misleads |
| Two-way grid (hour by weekday, item by item) | heatmap with a sequential scheme and values available on demand | small multiples of bars, when exact comparison within one row matters more than the overall pattern |

4. Set scales from the encoding. Start bar axes at zero, because bar length encodes the value. Truncating the y-axis enlarged viewers' judgement of effect size across several chart types, and marking the truncation did not remove the effect (Correll, Bertini & Franconeri, 2020); truncate a line or dot axis only when the question is the variation itself, not its size against zero, and expect readers to see larger differences. Use a log scale for multiplicative change and label it. Set the aspect ratio so the slopes that matter are readable, starting from banking toward 45 degrees (Cleveland, McGill & McGill, 1988) as a heuristic only (Talbot, Gerth & Hanrahan, 2012).
5. Never draw a line across a period with no data, because a line asserts values between its points (follows from expressiveness). Avoid two y-axes for different quantities on one chart and 3D effects on 2D data (heuristic).
6. Choose colour by attribute type: sequential schemes for ordered quantities, diverging schemes around a meaningful midpoint, distinct hues only for categories, and few enough categories that each can be labelled (heuristic). Use schemes tested for colour-vision deficiency (Harrower & Brewer, 2003). Never use a rainbow scheme for a quantity: in a study of 21 medical students finding low-stress regions in arteries, a rainbow map led to more missed regions than a perceptually ordered diverging map (Borkin et al., 2011); Borland and Taylor (2007) argue the case without new measurement. Never carry meaning by colour alone (WCAG 2.2, 1.4.1), and give graphical marks needed to read the chart a contrast of at least 3:1 against adjacent colours, including neighbouring segments and regions, not only the background (WCAG 2.2, 1.4.11). Choose class breaks for binned colour (quantile, equal interval, natural breaks) by the question and state which was used.
7. Reduce clutter by aggregating, filtering and splitting into small multiples before shrinking marks. Label marks directly where space allows; use a legend only when it does not (heuristic). Give every chart its units, its source, the date of the data and the number of records behind it.
8. In explain mode (heuristic), draw the reader to the finding: highlight the focal series against muted context, annotate the point that carries the message, and add the reference it is judged against (a target, last year, the average).
9. Show uncertainty wherever groups differ in size or estimates vary: intervals, sample counts on each group, or marks faded by sample size. A rate drawn without its count invites a reader to rank noise. Intervals describe how precise each estimate is; the null model in Section 4 asks whether a pattern exists at all. A reported pattern needs both.

---

## 4. Separate Pattern from Chance

A chart always shows something. This section decides whether it is worth reporting.

1. For each pattern to report, name the null model: what the chart would look like if nothing of interest were happening. Build it by shuffling the data while keeping the constraints that are not in question (each item's frequency, each container's size, each period's volume).
2. Plot observed against expected (ratio, lift or residual) whenever frequencies differ. Two rare items that never meet may do so by chance; two common items that never meet show avoidance. Raw counts cannot tell these apart.
3. Ratios such as lift and pointwise mutual information swing wildly at low counts: show the count beside each ratio, shrink small-count ratios toward the expected value or set a minimum count from the null model's spread, and use a funnel plot when ranking many groups of different sizes.
4. Normalise by exposure. A map of counts is usually a map of population; a trend in totals is usually a trend in volume.
5. Before claiming a pattern seen in exploration, run a lineup (Buja et al., 2009; Wickham et al., 2010): place the real chart at a random position among 19 charts drawn from the null model and ask a reader who has not seen the real chart to pick the one that differs. With one such reader, a correct pick happens by chance 1 time in 20 (p = 0.05); with several independent readers, take the p-value from the binomial count of correct picks. Fewer decoys make a weaker test; say how many were used. When no such reader is available, compute a statistic for the pattern on the real data and on many null shuffles and report where the real value falls (a permutation test).
6. Count the views and subsets tried. Every extra view is another chance to find a pattern by accident (Gelman & Loken, 2013; Pu & Kay, 2018): in an experiment on synthetic data with known ground truth, over 60 per cent of the insights users reported from free exploration were false (Zgraggen et al., 2018). Report exploratory findings as conjectures and confirm them on data not used to find them: a later period, a held-out sample, another source.
7. Check the encoding algebraically (Kindlmann & Scheidegger, 2014): a change in the data that matters to the question must produce a visible change, and a change that does not matter (row order, a relabelling, a unit change with a labelled axis) must not. A failure on either side means the chart can mislead.

---

## 5. Design Interaction and Dashboards

Add interaction only in explore mode or when readers bring different questions; an explanatory chart should work printed.

1. Give each interaction a follow-up question it answers. Order them as overview first, then zoom and filter, then details on demand (Shneiderman, 1996). This order is a design heuristic, not a measured result; keep it unless a reader test shows another order works better.
2. Link views: a selection in one highlights the same records in every other view.
3. Offer pivots: let the reader pick one item and see what relates to it (what precedes and follows it, what co-occurs, what never co-occurs against its expected count), restricted to a chosen window. Picking a related item makes it the new pivot.
4. Make every state reachable without hover: by tap, by keyboard, and by URL, so a reader can share exactly what they see. On touch, inspect dense marks by drag-and-lift with the readout outside the finger, started so the page still scrolls (`interface-design`, Rules 3 and 4, Principle 3).
5. Provide the underlying table, or a text summary of each finding, for readers who cannot see the chart.
6. Keep each exploratory interaction under 500 ms on the slowest target device (`interface-design`, Rule 9): added latency of 500 ms cut how much of the data analysts covered and how many observations they made (Liu & Heer, 2014). Precompute aggregates the interactions need rather than recomputing on each event.
7. For a dashboard read repeatedly, lay views out by the order of the reader's questions, show the time the data was last updated and mark stale data, and give every headline number the baseline it is judged against.

---

## 6. Build

1. Separate the pipeline into stages, each testable alone: raw records, a tidy table (one row per observation, one column per variable; Wickham, 2014), derived measures including null expectations, the aggregated data each view needs, and rendering. Keep transformations out of rendering code.
2. Report what each stage drops. Count rows in and out of every join and filter; list unmatched keys instead of discarding them silently.
3. Prefer a declarative grammar of graphics, which maps data columns to channels (Wilkinson, 2005; Wickham, 2010), to placing marks by hand. Drop to a lower-level drawing interface only for a form the grammar cannot express.
4. Aggregate before rendering. Set the number of marks by what the reader can resolve and the display can draw, not by the row count.
5. Render as vector graphics by default, for sharpness and accessibility. Switch to raster or GPU rendering only when a measured frame takes longer than the display's frame interval (16.7 ms at 60 Hz) on the slowest target device.
6. Design for the smallest target screen first, and check the fit by numbers, not by eye, in CSS pixels. Assume no data or bandwidth budget unless the user names one; on a phone the limits are the finger, the hand and the width. Use the narrowest width the user names, or 320 CSS pixels when none is named.
   - **Resolution check**: for each axis, divide the pixels available at the narrowest width by the number of rows or marks on it. A row that holds one series encoding a quantity by its height needs at least 6.8 mm as a line or area chart (about 42 CSS pixels on a phone), or 1.7 mm as a two-band horizon chart (about 11 CSS pixels). On desktop monitors, estimation error for one-series line charts stayed flat down to 24 screen pixels (6.8 mm), the fastest size without accuracy loss, and rose as charts shrank below it; two-band horizon charts held accuracy down to 6 pixels (1.7 mm), and the authors recommend them at those heights (Heer, Kong & Agrawala, 2009). Bars, list rows and heatmap rows were not measured. The millimetres carry to phones on the assumption that reading distance is similar, which was not measured. A row the reader must identify by name needs its label at body text size (`interface-design`, Rule 6) or must be reachable by drag-and-lift selection (`interface-design`, Rule 3). No study reviewed sets a minimum height for a row that encodes by colour or only marks presence; for those, the label and selection checks and the contrast rule in Section 3, step 6 (applied to the lightest step of the scheme) are the test.
   - **When the check fails**: aggregate rows into the groups the question needs, filter to the rows the question names, or let the view scroll inside its own frame with the axis and labels fixed. Never shrink rows below the minimum to fit the screen.
   - **Layout**: for ranges over time on phones, prefer a linear layout to a radial one; 87 crowd workers on their own phones were faster with linear layouts at similar error (Brehmer et al., 2019). Other data on radial layouts was not tested there.
   - **Change over time**: to compare trends of items in a scatterplot on a phone, prefer small multiples to animation; 96 crowd workers were faster with small multiples on most tasks, but less accurate on two of nine tasks and less confident (Brehmer et al., 2020); part of the speed gap came from watching the animation loop. Reflow small multiples into fewer columns rather than shrinking them. Mark this check not applicable when the view shows no change over time.
   - **Touch**: size and space every selectable mark, legend entry and control by `interface-design`, Rules 1 to 4; do not restate those numbers here.
7. For records about people, apply the data owner's disclosure rule before rendering: suppress or merge cells below its minimum size, and check that combining filters cannot isolate one person. Restrict record-level detail to readers allowed to see it.

---

## 7. Verify

The chart is done when every check below passes. Write the expected result of each before running it. When the data or a reader is not yet available, list the check as pending with its expected result; never report a pending check as passed.

1. **Data**: totals in the chart reconcile with totals in the source; the row counts reported in Section 6 match what is expected.
2. **Encoding**: for a small fixture with known values, each mark's position, length or colour matches its value. Spot-check marks in the real chart against the data, including the largest, the smallest and one outlier.
3. **Algebra**: the checks from Section 4, step 7, pass.
4. **Access**: contrast meets the thresholds in Section 3; the chart reads correctly under simulated colour-vision deficiency; every interaction works by keyboard and by touch, and the touch checks in `interface-design` pass; the text alternative states the same findings.
5. **Rendering**: the resolution check in Section 6, step 6 passes at the narrowest width; the chart reads at the smallest and largest target sizes, in light and dark themes where both exist, and with the longest real labels.
6. **Reader**: give a reader who did not build it the chart and one question from Section 1. They answer correctly, from the chart alone, without help. A reader who needs the builder's explanation means the chart failed, not the reader.

To critique an existing visualization, run Sections 1 to 4 and Section 7 against it, plus Section 5 for interactive views and dashboards and Section 6, step 7 for data about people: name the question it answers, check its typing, channels, scales and colour, check whether its patterns survive their null model, and run the reader check. Report each failure with its location and the fix, and give a verdict under the Verdict Rule in `feedback`.

---

## 8. Design Record

Produce one entry per question, in this order:

1. **Question**: the task, the reader, and the answer that would change what they do
2. **Mode**: explore or explain, and why
3. **Reading and unit**: which reading from Section 2 and which unit of analysis, and why; the readings rejected, each with its reason
4. **Form and encodings**: the form, each channel and the attribute on it, and the reason, including any trade-off accepted
5. **Null model**: what chance would look like, how observed is shown against it, and why that null; "none needed" only for lookups
6. **Interaction**: each interaction and its follow-up question, or "static"
7. **Checks**: the Section 7 checks with their expected results and status (passed, failed, pending)
8. **Gaps**: missing fields and the fix or the dropped question
9. **Disclosure**: for data about people, the rule applied and what it suppressed; otherwise "not personal data"

---

## Sources

- Borland, D., & Taylor, R. M. (2007). Rainbow color map (still) considered harmful. *IEEE Computer Graphics and Applications*, 27(2).
- Borkin, M. A., Gajos, K. Z., Peters, A., Mitsouras, D., Melchionna, S., Rybicki, F. J., Feldman, C. L., & Pfister, H. (2011). Evaluation of artery visualizations for heart disease diagnosis. *IEEE Transactions on Visualization and Computer Graphics*, 17(12).
- Brehmer, M., Lee, B., Isenberg, P., & Choe, E. K. (2019). Visualizing ranges over time on mobile phones: A task-based crowdsourced evaluation. *IEEE Transactions on Visualization and Computer Graphics*, 25(1).
- Brehmer, M., Lee, B., Isenberg, P., & Choe, E. K. (2020). A comparative evaluation of animation and small multiples for trend visualization on mobile phones. *IEEE Transactions on Visualization and Computer Graphics*, 26(1).
- Buja, A., et al. (2009). Statistical inference for exploratory data analysis and model diagnostics. *Philosophical Transactions of the Royal Society A*, 367.
- Cleveland, W. S., McGill, M. E., & McGill, R. (1988). The shape parameter of a two-variable graph. *Journal of the American Statistical Association*, 83(402).
- Cleveland, W. S., & McGill, R. (1984). Graphical perception. *Journal of the American Statistical Association*, 79(387).
- Correll, M., Bertini, E., & Franconeri, S. (2020). Truncating the y-axis: Threat or menace? *Proceedings of CHI 2020*.
- Gelman, A., & Loken, E. (2013). The garden of forking paths. Working paper, Columbia University.
- Harrower, M., & Brewer, C. A. (2003). ColorBrewer.org. *The Cartographic Journal*, 40(1).
- Heer, J., Kong, N., & Agrawala, M. (2009). Sizing the horizon: The effects of chart size and layering on the graphical perception of time series visualizations. *Proceedings of CHI 2009*.
- Heer, J., & Bostock, M. (2010). Crowdsourcing graphical perception. *Proceedings of CHI 2010*.
- Javed, W., McDonnel, B., & Elmqvist, N. (2010). Graphical perception of multiple time series. *IEEE Transactions on Visualization and Computer Graphics*, 16(6).
- Kindlmann, G., & Scheidegger, C. (2014). An algebraic process for visualization design. *IEEE Transactions on Visualization and Computer Graphics*, 20(12).
- Liu, Z., & Heer, J. (2014). The effects of interactive latency on exploratory visual analysis. *IEEE Transactions on Visualization and Computer Graphics*, 20(12).
- Mackinlay, J. (1986). Automating the design of graphical presentations of relational information. *ACM Transactions on Graphics*, 5(2).
- Munzner, T. (2009). A nested model for visualization design and validation. *IEEE Transactions on Visualization and Computer Graphics*, 15(6).
- Munzner, T. (2014). *Visualization Analysis and Design*. CRC Press.
- Pu, X., & Kay, M. (2018). The garden of forking paths in visualization. *Proceedings of BELIV 2018*.
- Shneiderman, B. (1996). The eyes have it. *Proceedings of the IEEE Symposium on Visual Languages*.
- Stevens, S. S. (1946). On the theory of scales of measurement. *Science*, 103(2684).
- Talbot, J., Gerth, J., & Hanrahan, P. (2012). An empirical model of slope ratio comparisons. *IEEE Transactions on Visualization and Computer Graphics*, 18(12).
- W3C (2023). *Web Content Accessibility Guidelines (WCAG) 2.2*.
- Wickham, H. (2010). A layered grammar of graphics. *Journal of Computational and Graphical Statistics*, 19(1).
- Wickham, H. (2014). Tidy data. *Journal of Statistical Software*, 59(10).
- Wickham, H., Cook, D., Hofmann, H., & Buja, A. (2010). Graphical inference for infovis. *IEEE Transactions on Visualization and Computer Graphics*, 16(6).
- Wilkinson, L. (2005). *The Grammar of Graphics* (2nd ed.). Springer.
- Zgraggen, E., Zhao, Z., Zeleznik, R., & Kraska, T. (2018). Investigating the effect of the multiple comparisons problem in visual analysis. *Proceedings of CHI 2018*.

---

## Failure Modes

- Drawing the chart the data suggests before writing the reader's questions, so the view answers nothing anyone asked
- Typing the dataset once and stopping, so a sequence corpus is only ever counted as a table and its transitions, collocations and turnover are never seen
- Treating the first entity named as the only unit of analysis, so containers, places, periods and the observer are never the row
- Repeating the reader's own examples back as the exploration, with no reading or method they did not bring
- Ranking quantities by area, angle or colour when position or length was available
- Using a categorical hue scheme or a rainbow for a quantity, or an ordered ramp for categories
- Starting a bar axis above zero, or plotting a map of raw counts that reproduces population
- Reporting that two items never co-occur without comparing it to their expected co-occurrence, or ranking lift scores built on a handful of records
- Reporting a lineup as a test when it used a few decoys or a reader who had already seen the real chart
- Showing a cross-group trend that reverses within subgroups, or an area result that depends on the boundaries chosen, without saying so
- Publishing small cells or filter combinations that identify a person in data about people
- Claiming a pattern found after many views without a lineup, a held-out check, or a conjecture label
- Drawing a placeholder for a field the data lacks (an invented duration, a guessed location) so the chart looks complete
- Rendering every raw row as a mark, then switching renderer for speed when aggregation would have removed the need
- Fitting every row onto a phone screen by shrinking rows below the resolution check (hundreds of rows a pixel or two tall), instead of aggregating, filtering or scrolling
- Putting essential information only in hover, only in colour, or only in the visual, with no text alternative
- Marking the chart done because it renders, without the encoding spot-check and the fresh-reader check, or reporting a pending check as passed
- Critiquing a chart's styling while missing that it answers the wrong question
