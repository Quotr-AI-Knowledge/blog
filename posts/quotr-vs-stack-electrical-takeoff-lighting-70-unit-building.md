---
title: "Quotr vs. STACK for Electrical Takeoff Lighting in a 70 Unit Building"
description: "A 70-unit multifamily lighting takeoff comparison of Quotr and STACK across fixture marks, unit multipliers, estimate links, cost review, and revisions."
slug: quotr-vs-stack-electrical-takeoff-lighting-70-unit-building
pubDate: 2026-12-18
authors:
  - wenjing-lin
tags:
  - electrical
  - takeoff
  - estimating-software
  - software-comparison
  - ai-estimating
draft: false
category:
  - software
showOn:
  - industry-insights
bannerImage: ../images/posts/stack-vs-quotr.ai.jpg
bannerImageAlt: Quotr and STACK compared for electrical lighting takeoff
postBannerImage: ../images/posts/stack-vs-quotr.ai.jpg
postBannerImageAlt: Quotr and STACK compared for electrical lighting takeoff
---
Authors: [Wenjing Lin](../authors/wenjing-lin.md)

**Short answer:** On a 70-unit project with 13 apartment layouts and 33 fixture types, Quotr and STACK handled six parts of the lighting estimate differently. STACK made it easy to reuse standard material and labor assemblies. Quotr brought the drawings, AI Agent, and estimate into one workspace. The Agent could link a full sheet of fixture counts to existing estimate lines in one batch, and the estimator could check each formula against the drawing in split view.

|                      |                                                                                   |                                                                              |
|----------------------|-----------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| **Task**             | **Quotr**                                                                         | **STACK in this project**                                                    |
| **Workspace**        | Review drawings and estimate lines side by side on the estimate page.             | Use separate sections for takeoff, estimates, and reports.                   |
| **Fixture counts**   | Give the Agent a scope, naming convention, and rules for placing count marks.     | Create a Count takeoff and use Autocount to find repeated symbols.           |
| **Unit multipliers** | Group marks by layout and fixture tag, then apply the unit count in each formula. | Assign layout labels and set measurement multipliers.                        |
| **Estimate setup**   | Generate lines from measurement groups or keep an existing priced estimate.       | Bring takeoffs and quantities into the worksheet and group them by label.    |
| **Quantity links**   | Match groups to lines by layout and tag, then preview formulas in batches.        | Attach items or assemblies to a takeoff or add them in the worksheet.        |
| **Cost review**      | Compare material prices and labor allowances for the same tag across layouts.     | Review library items, assembly inputs, and costs in grouped worksheet views. |

One estimate held all 116 line items. Grouping by apartment layout showed the fixture count per unit and the number of units it applied to. Grouping by fixture tag showed building totals and unit prices. Both views drew on the same measurements.

## Scope and timing

The comparison covers fixture supply and installation. It excludes branch wiring, lighting controls, and distribution equipment. The STACK workflow started with a new estimate and used the standard worksheet. The Quotr linking exercise started with prices already entered. STACK IQ was outside the scope. Because the starting points differed and neither run had a complete time log, the comparison uses batch sizes, approvals, and review steps to describe the work.

## How the workspace affects a quantity check

An estimate line shows 20 downlights. The drawing shows two. To verify the line, an estimator needs the apartment layout, the two count marks, and the multiplier for the ten apartments that share that layout. The difference between the two workspaces becomes clear when those three details need to be checked together.

### STACK organizes the work by task

In STACK, Plans & Takeoffs holds the drawings and measurements. Estimates contains the worksheet, and Reports provides summaries. The takeoff view gives most of the space to the drawing. The worksheet puts measured quantities, purchase quantities, waste, and unit costs in separate columns. An estimator can group the rows by layout, keep the relevant columns visible, and save the view for future reviews.

For a material price check, grouping the worksheet by fixture tag may be enough. If one layout has an unusually high quantity, the next step is to check the area covered by the takeoff and the multiplier applied to it. The question has shifted from comparing prices down a column to locating the source of a single row.

### Quotr keeps the plan and estimate in view

Quotr’s compact workspace brings together the drawing, measurement tools, Agent conversation, and estimate details. During takeoff, the drawing can occupy most of the screen. During review, split view puts the marked plan beside the estimate. The Agent can also answer questions about a fixture’s pricing assumptions from the same workspace.

For layout A1.2, the estimator can keep the enlarged unit plan visible on one side and open the F02 cost details on the other. Two marks belong to measurement group E9. The estimate references E9 × 10, giving 20 downlights. The same line shows the material unit price, labor hours per fixture, and extended labor cost.

**Two rows can agree on quantity and still point to the wrong apartments.** A1.2 and A2.2 each occur ten times, and both have two F02 downlights per apartment. Swapping their references would leave both rows at 20. With the plan alongside the formulas, the reviewer can check that E9 contains the two marks inside A1.2.

Keeping the enlarged plan in view also lets the reviewer check the remaining fixture tags in that layout before moving to the next one. That saves repeated trips back to the same detail on a sheet of similar apartments.

## How fixture marks retain their unit type

A single electrical sheet can contain several enlarged apartment plans. Identical F02 symbols in two kitchens may represent ten apartments in one layout and fourteen in another. The symbol identifies the fixture type. Its location determines which multiplier applies.

### STACK uses labels to separate apartment layouts

In Plans & Takeoffs, the estimator creates a Count takeoff such as Light F02. Autocount can find repeated symbols for review. Measurement labels record the layout, and multipliers account for repeated units. Grouping the worksheet by label reveals the fixtures assigned to each layout.

Keeping the fixture tag separate from its location lets a team use the same takeoff across layouts and regroup quantities by floor, area, or unit type. When several layouts share a sheet, the estimator needs to apply the right label and multiplier to each set of marks. Corridor fixtures outside the apartments need a separate count.

### Quotr accepts scope, grouping, and naming rules in one prompt

The Quotr AI Agent can place editable count marks on the drawing from a written instruction. The estimator can limit the scope to a single typical unit or cover the entire sheet. A prompt for this project could read as follows.

> *Mark the light fixtures in each apartment on this sheet. Keep the layouts separate and create one count group per fixture tag. Name each group “Unit \[layout\] Light \[tag\].” Count each typical plan once. Leave unit multipliers out of the drawing counts. Exclude legends, fixture schedules, and common corridors. Flag any symbols that need review.*

Under that convention, the same downlight appears in two groups named Unit A1.2 Light F02 and Unit K2.1 Light F02. The Agent can reuse the layout and tag when it builds estimate lines. The estimator can tell which group belongs to which plan without reconstructing that relationship during pricing.

### Review the marks before applying multipliers

Start at the edges of each unit plan, then check fixture tags against the lighting schedule. Legend symbols, duplicate enlarged details, and corridor lights between adjacent apartments can inflate a count. Any marks added by hand can follow the same naming and linking rules as the Agent’s marks.

## From a typical unit to one building estimate

Each estimate line identifies a layout or area and a fixture tag. For a typical apartment, the quantity equals the fixture count on that plan multiplied by the number of matching units. For common areas, the estimate uses the actual count. The following summary groups the F02 downlights by location.

|                                  |                   |                |              |
|----------------------------------|-------------------|----------------|--------------|
| **F02 location**                 | **Per apartment** | **Apartments** | **Fixtures** |
| **A1.2**                         | 2                 | 10             | 20           |
| **K2.1**                         | 2                 | 14             | 28           |
| **Other 11 layouts**             | Varies by layout  | 46             | 117          |
| **Common areas, floors 1 and 2** | Direct count      | —              | 19           |
| **Total**                        | —                 | 70             | 184          |

F02 occupies 14 lines in the estimate. Thirteen residential lines account for 165 downlights. One common-area line adds 19. Grouping by tag gives the full installed quantity of 184. Expanding any layout reveals the unit count behind it. Any contractually required spares belong on a separate supply line.

### STACK carries takeoff quantities into the worksheet

A new STACK estimate can already show Light F02 at 184 EA even when the unit cost is still zero. The estimator can open Add Items & Assemblies from the takeoff or the worksheet to assign fixture materials, installation labor, or a preconfigured assembly.

The library organizes products and installation methods. The measurement records carry the layout information. An estimator looking up F02 can use one assembly across multiple layouts wherever the specification and installation conditions match. Saving a configured takeoff in the Takeoff Library makes it available for later projects.

### Quotr can build new lines or preserve existing prices

Starting with a blank estimate, the estimator can ask the Agent to read the reviewed measurement groups, organize them by layout, and create one line per fixture tag. Each line can use EA as its unit and show material and installation labor separately. Common areas, the garage, the roof, and exterior lighting can retain their own groups for sheet-by-sheet review.

When supplier quotes or company rates are already in place, the Agent can match existing lines and update only their measurement references. That lets the team keep its pricing work as drawings, quotes, and addenda arrive at different times.

## How automatic linking keeps quantities current

The formulas 2 × 10 and E9 × 10 both return 20 fixtures today. The first stores a fixed count. The second reads the count from measurement group E9. When the marks in E9 change, the linked formula can recalculate the installed quantity. **Checking the reference matters even when the original quantity was correct.**

### STACK links cost items to takeoffs

The estimator selects a takeoff and attaches an item or assembly. If each downlight requires one mounting kit and a standard labor allowance, the assembly can store both relationships. A change in the measured count then updates material and labor quantities according to the assembly rules. Each additional count mark uses the existing setup.

### Quotr matches measurement groups to estimate lines in batches

The first residential sheet contained six layouts and 71 fixture marks. Grouping by layout and tag produced 32 measurement groups. The estimator supplied the unit counts and limited the Agent’s edits to quantity formulas on that sheet. The preview retained the existing groups, material prices, and labor rates.

|                    |                      |                    |              |
|--------------------|----------------------|--------------------|--------------|
| **Layout and tag** | **Original formula** | **Linked formula** | **Fixtures** |
| **A1.2 · F02**     | 2 × 10               | E9 × 10            | 20           |
| **A2.2 · F02**     | 2 × 10               | E11 × 10           | 20           |
| **E1.1 · F03**     | 6 × 5                | E34 × 5            | 30           |

The first check is the measurement group, followed by the multiplier. In the third row, E34 contains the six F03 marks in layout E1.1. Five apartments share the layout, so the linked line still returns 30. The estimate retains its original quantity and can now respond to changes in those six marks.

### What one approval covered

**One approval applied all 32 formulas on the first sheet.** The next two sheets accounted for 24 and 17 lines. Across three batches, the same matching rule covered 73 residential lines. Another 43 lines referenced direct counts in common areas, the garage, roof, and exterior. The final estimate linked 116 lines to 116 distinct measurement groups.

Quotr reduced the need to find each group, type its reference, and enter the multiplier row by row. The estimator could review a sheet at a time and focus on repeated tags, references that crossed layout boundaries, and unmatched lines. In STACK, the setup effort depends on how many assemblies the company already has. A standard installation detail can be reused once the team has configured it.

## Reviewing material prices, labor, and revisions

Both platforms turn measured quantities into material and labor costs. The distinction lies in how the team maintains rates and identifies exceptions across apartment layouts.

### Compare prices across all occurrences of a fixture

In STACK, the estimator can select company library items or look up regional costs in a pricing library available to the account. F02 is a project-specific tag. Before selecting a cost item, the estimator needs to check the fixture schedule for type, wattage, mounting method, and accessories. If an assembly already includes installation labor, adding a separate labor item would count it twice.

In Quotr, a read-only request can ask the Agent to group all 116 lines by the 33 fixture tags and report material unit prices, labor hours per fixture, and hourly rates. For F02, that brings the prices from 14 lines together. A difference in labor hours may be justified. The same fixture can cost more to install in a high common-area ceiling than in an apartment, even when the supplier quotes one price for both.

### What should change when a fixture is replaced?

Suppose a revision replaces one F02 in every A1.2 apartment with a different fixture. All other layouts stay the same. In STACK, the review starts with the two takeoffs and their assemblies under the A1.2 label. In Quotr, it starts with the measurement groups and linked formulas for A1.2. The table shows the expected result of this illustrative change.

|                                  |             |             |
|----------------------------------|-------------|-------------|
| **Quantity check**               | **Before**  | **After**   |
| **F02 in A1.2**                  | 2 × 10 = 20 | 1 × 10 = 10 |
| **F02 elsewhere**                | 164         | 164         |
| **F02 building total**           | 184         | 174         |
| **Replacement fixtures in A1.2** | 0           | 10          |

The building still has the same number of lights. The estimate must deduct ten F02 fixtures, add ten replacements, and account for the material price and labor allowance of each type. The Quotr Agent can list affected lines by layout so the reviewer can confirm that other apartments and common areas stayed unchanged.

### Which workflow fits the next bid?

STACK is a strong fit for contractors with established assemblies and consistent installation methods. For projects with several layouts per sheet, staggered pricing, and frequent revisions, **Quotr pairs batch editing with a direct visual check of each estimate line.** The Agent can reuse the same layout and fixture tags to build lines and link measurements. Split view lets the estimator verify the result against the plan.

That distinction matters when two rows both say 20. A total alone cannot tell the reviewer which apartments will be affected by the next revision. The drawing and the linked formula together can.
