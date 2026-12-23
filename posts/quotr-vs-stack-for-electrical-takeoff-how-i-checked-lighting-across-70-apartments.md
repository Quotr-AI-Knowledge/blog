---
title: "Quotr vs. STACK for Electrical Takeoff: How I Checked Lighting Across 70 Apartments"
description: Two estimate lines each showed 20 F02 fixtures. See how Quotr and STACK
  trace each line back to the right apartment type across 70 apartments.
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
bannerImage: ../images/posts/quotr-stack-70-apartments-10-e11-and-its-linked-estimate-line.png
bannerImageAlt: Quotr split view showing two blue F02 fixture marks in apartment type A2.2 on sheet E-401 and the linked estimate formula E11 × 10.
postBannerImage: ../images/posts/quotr-stack-70-apartments-10-e11-and-its-linked-estimate-line.png
postBannerImageAlt: Quotr split view showing two blue F02 fixture marks in apartment type A2.2 on sheet E-401 and the linked estimate formula E11 × 10.
---
Authors: [Wenjing Lin](../authors/wenjing-lin.md)

Two estimate lines each showed 20 F02 fixtures. One belonged to apartment type A1.2, the other to A2.2. Swapping their takeoff links would leave both the fixture count and the bid total unchanged. How could an estimator catch that error before submitting a bid?

This comparison follows the same electrical drawings for 70 apartments across 13 unit types. It covers workspace layout, fixture marking, unit multipliers, estimate creation, quantity linking and cost review, with a closer look at how the Quotr AI Agent handles repeated layouts.

## How Quotr and STACK handled the same lighting estimate

| Task | Quotr | STACK on this project |
| --- | --- | --- |
| Workspace | Mark, measure and price in one workspace. Review plans and quantities side by side. | Mark on the takeoff page. Open Estimates to price the work and return to the plan to check locations. |
| Mark fixtures | Give the Agent a scope and fixture tags. It marks and names the groups. | Create a count, then mark the fixtures individually or use Autocount to find repeated symbols. |
| Unit types | Group by layout and tag. Multiply each typical count by the units of that type. | Assign unit-type labels and set the multiplier for each group of measurements. |
| Build estimate | The Agent creates lines by layout and tag, separating material and labor. | Quantities flow into the worksheet. Add materials and labor or select an assembly. |
| Link quantities | The Agent matches measurement groups to lines by layout and tag. | Select a takeoff and assign the corresponding item or assembly. |
| Review costs | Compare unit prices and hours per fixture across layouts by tag. | Filter and expand groups to check unit costs and installation hours. |

## Scope and method

The comparison followed the work in order, tracking where the estimator switched views, which tasks ran in batches and which required individual selections.

1. **Import the plans.** Start a new project in each platform with the same drawings, unit types and apartment counts. Limit the scope to fixture supply and installation.
2. **Mark the fixtures.** Check tags against the fixture schedule. Count each type in a typical unit plan and keep common areas separate.
3. **Build the estimate.** Break out materials and labor by unit type and fixture tag. Keep separate lines for the same fixture in different layouts.
4. **Link the quantities.** Multiply each per-unit count by the number of matching apartments. Trace the result back to its marks and multiplier.
5. **Check prices.** Verify specifications, mounting conditions, price sources, installation hours and labor rates. Check for missing or duplicated costs.

## 01 · Workspace layout — Tracing a bid line back to the plan

### STACK — Locate the marks, then check the worksheet

To check the 20 F02 fixtures in A1.2, open that unit type in Plans & Takeoffs. The left panel shows the total for all A1.2 apartments. The two teal checks on the right mark the fixtures in one apartment.

![STACK Plans & Takeoffs shows two teal F02 marks on the A1.2 plan and 20 fixtures for ten apartments.](../images/posts/quotr-stack-70-apartments-01-stack-takeoff-for-a1-2.png)

*Figure 1. STACK takeoff for A1.2.*

Switch to Estimates and find Light F02 under A1.2. The EA column shows 2 and Measured Quantity shows 20 EA. The worksheet makes it easy to compare quantities across rows. To inspect a particular location, return to the takeoff view.

![STACK shows 2 EA per A1.2 apartment and a measured quantity of 20 EA for F02.](../images/posts/quotr-stack-70-apartments-02-per-unit-and-total-counts-in-stack.png)

*Figure 2. Per-unit and total counts in STACK.*

### Quotr — Check the plan and formula side by side

Quotr keeps tools in panels beside the drawing. Collapse the panels for marking, then open Estimate for review. Filter for F02 and select A1.2. Two purple marks appear on the left, with E9 × 10 on the right. The A2.2 line below has the same quantity but references E11.

![Quotr displays the two purple F02 marks in A1.2 beside the selected estimate row with formula E9 × 10.](../images/posts/quotr-stack-70-apartments-03-quotr-split-view-for-a1-2.png)

*Figure 3. Quotr split view for A1.2.*

**Split view saves steps when reviewing a series of lines.** Select the next line to compare its marks and formula without switching pages, finding the unit plan again and returning to the original row.

## 02 · Fixture marking — Six unit types on one sheet

### STACK — Create a count by fixture tag and label the unit type

All six layouts on E-401 include F02. Choose Count under New Takeoff, name it Light F02 and select a color and symbol. The layouts share the takeoff, with Unit Type labels distinguishing the marks. Review Autocount matches to exclude legends and symbols outside the unit.

![STACK New Takeoff menu with the Count option.](../images/posts/quotr-stack-70-apartments-04-stack-count-tool.png)

*Figure 4. STACK Count tool.*

![STACK name and marker settings for Light F02.](../images/posts/quotr-stack-70-apartments-05-f02-symbol-settings.png)

*Figure 5. F02 symbol settings.*

### Quotr — Set the scope, groups and naming rules in one prompt

The estimator specified the sheets, unit boundaries and counting rules in a single prompt. The Agent grouped the marks as “Unit [type] Light [tag]” and excluded legends, switches and controls. Each plan represented one apartment before any multiplier was applied.

![English Quotr Agent prompt to mark one typical apartment per layout, group by fixture tag and exclude controls.](../images/posts/quotr-stack-70-apartments-06-quotr-agent-prompt-for-marking-fixtures-by-unit-type.png)

*Figure 6. Quotr Agent prompt for marking fixtures by unit type.*

The six layouts yielded 32 groups and 71 marks. Filtering the current page for F02 left six groups. The estimator checked each group and added missing marks manually. The same names carried through to the estimate.

![Six apartment plans on E-401 and the Quotr list of 32 count groups for the sheet.](../images/posts/quotr-stack-70-apartments-07-unit-groups-on-e-401.png)

*Figure 7. Unit groups on E-401.*

![Quotr filtered to six F02 measurement groups on the current sheet, including E9 and E11.](../images/posts/quotr-stack-70-apartments-08-f02-marks-by-layout.png)

*Figure 8. F02 marks by layout.*

**Drawing review example.** If the electrical plan shows eight lights and the reflected ceiling plan shows ten, compare rooms on the same revision. In STACK, flag both locations and record the sheets. In Quotr, ask the Agent to draft a request for information for review. Confirm scope, supplier and mounting with the designer. If unresolved at bid time, state the allowance as permitted by the bid documents. This example was not tested on the project.

## 03 · Unit multipliers — From four marks to 40 fixtures

Use typical plans to count fixtures per apartment and floor plans to confirm unit numbers and repetition. Count a fixture shown on both drawings only once. Count corridors and other common areas separately so they do not inherit an apartment multiplier.

### STACK — Verify the unit label and measurement multiplier

Under Unit A2.2 x10, Light F02 shows 20 EA. The two teal marks on the plan represent one apartment. The group name helps identify the layout. Check the actual multiplier against the unit mix before pricing.

![STACK shows two teal F02 marks on the A2.2 plan and 20 EA in its group of ten units.](../images/posts/quotr-stack-70-apartments-09-a2-2-fixture-count-in-stack.png)

*Figure 9. A2.2 fixture count in STACK.*

### Quotr — Distinguish equal quantities by measurement ID

Selecting A2.2 in split view highlights two blue marks and shows E11 × 10. The A1.2 line above still uses E9 × 10. Each layout accounts for 20 installed lights. Only four symbols need checking on the two typical plans.

![Two blue F02 marks in A2.2 align with E11 × 10, while A1.2 uses E9 × 10.](../images/posts/quotr-stack-70-apartments-10-e11-and-its-linked-estimate-line.png)

*Figure 10. E11 and its linked estimate line.*

From left to right, the images show the original A1.2 plan, its E9 marks, the original A2.2 plan and its E11 marks. Match each symbol once by layout, position and tag. Then check the group and multiplier on each estimate line.

![Original and marked plans for A1.2 and A2.2 showing two F02 fixtures in each apartment, linked to E9 and E11 respectively.](../images/posts/quotr-stack-70-apartments-11-original-and-marked-f02-locations.png)

*Figure 11. Original and marked F02 locations.*

The author checked the final Quotr marks against the same drawing revision. All four marks matched, giving precision of 4/4. All four reference symbols were found, giving recall of 4/4. Both links and multipliers were correct, or 2/2. Swapping E9 and E11 would leave the total at 40 but reduce correct links to zero. No swap was found. This check covered only those two lines.

## 04 · How to build the estimate

### STACK — Bring in quantities, then assign costs

Create an Estimate and group the worksheet by Unit Type. A1.2 already shows 20 EA for F02, with blank material and labor unit costs. Add items from the takeoff or worksheet, or select an existing installation assembly from the company library.

![STACK shows measured counts for A1.2 before any material or labor costs are assigned.](../images/posts/quotr-stack-70-apartments-12-unpriced-stack-worksheet.png)

*Figure 12. Unpriced STACK worksheet.*

For a supplier inquiry, open Takeoff Quantity in Reports. Light F02 totals 184 fixtures across apartments and common areas.

![STACK Takeoff Quantity report totals 184 F02 fixtures.](../images/posts/quotr-stack-70-apartments-13-building-wide-f02-count.png)

*Figure 13. Building-wide F02 count.*

### Quotr — Ask the Agent to group by unit type and list each fixture

The estimator supplied unit counts, fixture tags, per-unit quantities and budget rates. The Agent created 116 lines in 19 groups with separate material and labor costs. Drawing measurements were linked in batches. A1.2 has four lines. A2.2 adds D01 for a fifth. Filtering for F02 returns 14 groups.

![English prompt excerpt for creating a lighting estimate with verified quantities and budget rates in Quotr.](../images/posts/quotr-stack-70-apartments-14-quotr-agent-prompt-for-building-the-lighting-estimate.png)

*Figure 14. Quotr Agent prompt for building the lighting estimate.*

![Quotr estimate groups for A1.2 and A2.2 with measurement formulas and calculated quantities.](../images/posts/quotr-stack-70-apartments-15-estimate-by-unit-type.png)

*Figure 15. Estimate by unit type.*

![Quotr filtering reveals F02 measurement IDs for common areas and apartment types K2.1, A2.2 and A1.2.](../images/posts/quotr-stack-70-apartments-16-f02-groups.png)

*Figure 16. F02 groups.*

The same estimate supports unit checks and supplier pricing. The 13 apartment types account for 165 F02 fixtures. Common areas add 19, for 184 installed. List contract spares separately to avoid charging installation labor on uninstalled fixtures.

| F02 location | Count basis | Units | Installed |
| --- | --- | --- | --- |
| A1.2 | 2 per unit | 10 | 20 |
| A2.2 | 2 per unit | 10 | 20 |
| K2.1 | 2 per unit | 14 | 28 |
| Other 10 unit types | By layout | 36 | 97 |
| Common areas, floors 1–2 | Direct count | — | 19 |
| Total | — | 70 | 184 |

## 05 · Quantity links — Matching each line to its fixtures

### STACK — Assign material and labor to a takeoff

Choose Add Items/Assemblies from the Light F02 menu or open Items and Assemblies in the takeoff settings. Two unit types can share an assembly when specifications, mounting and working conditions match. Expand each group to check its multiplier and cost quantities.

![STACK context menu showing Add Items/Assemblies on a lighting takeoff.](../images/posts/quotr-stack-70-apartments-17-adding-cost-items.png)

*Figure 17. Adding cost items.*

![STACK Light F02 settings with the Items and Assemblies panel.](../images/posts/quotr-stack-70-apartments-18-f02-takeoff-settings.png)

*Figure 18. F02 takeoff settings.*

### Quotr — Match by unit type and tag, then write formulas in batches

Limit the Agent to quantity formulas so line names, rates and groups stay intact. Start on the plan. Select E9 in A1.2 and the link panel identifies the F02 line for that layout, with a quantity of 20.

![Two purple F02 marks in A1.2 are linked to a 20-fixture estimate line worth $1,980.](../images/posts/quotr-stack-70-apartments-19-tracing-e9-to-the-a1-2-estimate-line.png)

*Figure 19. Tracing E9 to the A1.2 estimate line.*

Then work back from the estimate. Both apartment rows originally used 2 × 10. They now reference E9 and E11 separately. The common-area line uses E106 directly, with no apartment multiplier.

![Quotr F02 rows reference E106 directly for common areas and E9 × 10 and E11 × 10 for apartments.](../images/posts/quotr-stack-70-apartments-20-f02-formulas-and-measurement-ids.png)

*Figure 20. F02 formulas and measurement IDs.*

| Unit type and tag | Original formula | Linked formula | Installed |
| --- | --- | --- | --- |
| A1.2 · F02 | 2 × 10 | E9 × 10 | 20 |
| A2.2 · F02 | 2 × 10 | E11 × 10 | 20 |
| E1.1 · F03 | 6 × 5 | E34 × 5 | 30 |

One approval updated 32 lines on E-401. Across six layouts, 71 marks represented 439 installed fixtures. The estimator checked every formula, quantity and line amount. Material and installation rates for all six tags held, and no lines needed correction. The other residential sheets added 24 and 17 links. With 43 direct counts, all 116 lines had unique links. The separate plan check covered four F02 marks on two lines.

## 06 · Cost review — From specifications to installed cost

### STACK — Search by specification and check the assembly

Start with the fixture schedule. For F02, verify size, wattage, color temperature, mounting and accessories such as the driver. Search the library for “downlight.” The candidates have different specifications. Confirm the supplier’s scope, quote validity and whether the assembly already includes installation.

![STACK library search results for downlights with product options and unit costs.](../images/posts/quotr-stack-70-apartments-21-downlight-search-in-the-stack-library.png)

*Figure 21. Downlight search in the STACK library.*

With the budget rates in place, expand A1.2 and A2.2. Compare the purchase quantities, material and labor on both Light F02 lines. Each uses $65 for materials and $34 for labor per fixture. Scroll right to Subtotal. Each line covers 20 fixtures and totals $1,980.

![Both F02 groups in STACK show 20 fixtures, $65 for material and $34 for installation per fixture.](../images/posts/quotr-stack-70-apartments-22-material-and-labor-rates-by-layout.png)

*Figure 22. Material and labor rates by layout.*

![Each 20-fixture F02 line in STACK has a subtotal of $1,980.](../images/posts/quotr-stack-70-apartments-23-installed-costs-for-both-f02-lines-in-stack.png)

*Figure 23. Installed costs for both F02 lines in STACK.*

### Quotr — Compare rates by tag, then check labor by layout

Ask the Agent for a read-only summary of the 33 fixture types across 116 lines, including material prices, hours per fixture and labor rates. Compare all 14 F02 groups for consistency, then check whether mounting height, ceiling construction or access justifies different labor hours.

![Quotr shows 20 F02 fixtures per group, $65 material and $34 labor per fixture, and $680 labor for each group.](../images/posts/quotr-stack-70-apartments-24-f02-material-and-labor-costs-in-quotr.png)

*Figure 24. F02 material and labor costs in Quotr.*

The budget assumes 2.5 fixtures per hour, or 24 minutes each. At $85 per hour, labor is 0.4 × $85 = $34 per fixture. Each group of 20 costs $1,300 in materials and $680 in labor, totaling $1,980. This breakdown isolates differences in price, productivity or quantity.

## Revisions — More apartments or a different fixture?

A link swap between two 20-fixture rows can stay hidden until an addendum affects one layout. Both examples below start from the original 70 apartments and are independent calculations. The screenshots show the original records. Neither revision was applied in the platforms.

### Adding two A1.2 apartments affects four fixture types

In STACK, filter by A1.2. The four per-unit counts are 2, 2, 3 and 1. With ten apartments, they produce 20, 20, 30 and 10 fixtures. Check that the multiplier changes to 12 on all four takeoffs.

![STACK lists A1.2 per-unit counts of 2, 2, 3 and 1 with totals of 20, 20, 30 and 10.](../images/posts/quotr-stack-70-apartments-25-original-a1-2-quantities-in-stack.png)

*Figure 25. Original A1.2 quantities in STACK.*

In Quotr, E8, E9, E10 and E5 reference live measurements, but each formula contains its own multiplier of 10. This project used no shared unit-count variable. Changing the E9 line alone leaves the others untouched. Ask the Agent to preview all four edits and verify that only the multipliers change.

![Quotr A1.2 formulas multiply E8, E9, E10 and E5 individually by ten apartments.](../images/posts/quotr-stack-70-apartments-26-the-four-a1-2-formulas-in-quotr.png)

*Figure 26. The four A1.2 formulas in Quotr.*

With 72 apartments, the four quantities become 24, 24, 36 and 12. A1.2 rises from 80 to 96 fixtures, and building-wide F02 rises from 184 to 188. If the building stays at 70 units, deduct the displaced layout’s fixtures as well.

### Replacing one F02 in each of the ten A1.2 apartments

In STACK, keep the multiplier at ten and adjust the original and replacement takeoffs and costs. In Quotr, reduce E9 to one mark per apartment and create a new group for the replacement. A2.2 stays at 20 fixtures, included in the 164 unaffected fixtures below.

| Revision check | Before | Expected after | Net change |
| --- | --- | --- | --- |
| F02 in A1.2 | 2 × 10 = 20 | 1 × 10 = 10 | −10 |
| F02 elsewhere | 164 | 164 | 0 |
| All F02 fixtures | 184 | 174 | −10 |
| Replacements in A1.2 | 0 | 10 | +10 |

The original installed cost is $99. At $90 for materials and 0.6 hours at $85 per hour, the replacement costs $141 installed. Ten replacements add $250 in materials and two hours of labor worth $170. **The bid increases by $420 before markup.**

## Overall comparison — Where Quotr saves repeated work

This estimate covered 70 apartments, 13 layouts, 33 fixture types and 116 lines. Both platforms supported checks by layout and cost summaries by tag. **Quotr’s main advantage was carrying the same unit and fixture names from drawing marks into estimate creation, quantity links and cost review.**

**STACK makes it easy to reuse established cost assemblies.** The estimator creates takeoffs by tag and uses labels and multipliers to separate layouts. Quantities flow into the worksheet, where existing material and labor assemblies keep pricing consistent. New fixtures and local revisions still require cost selections and checks across plans, worksheets and reports.

**Quotr extends batch processing to marking and estimate creation.** A prompt defines scope, unit boundaries and naming. The Agent groups the marks and creates lines by unit type and tag. When budget rates are already in place, updates can be limited to quantity formulas. One approval linked 32 lines on the first residential sheet while preserving those rates.

**Split view changes the review process.** After comparing materials and hours by tag, the estimator can check the marks, measurement ID and multiplier beside the estimate. When addenda affect specific apartments, the same view helps verify both changed and unaffected layouts without repeatedly relocating them on the plans.

This comparison records steps, batch sizes and review results. Setup, counting and linking, corrections, export and AI processing were not timed separately under matched conditions, so no hours-saved estimate is reported.

### How electrical subcontractors can prepare for the next bid

**To check multipliers in-house,** use [Quotr electrical takeoff software](https://quotr.ai/software/trades/electrical/). Verify a typical plan and its unit count before applying the rules to other sheets. Include formulas in the Excel export and select all relevant layouts for the marked PDF.

![Quotr Excel export options include quantity calculation formulas in the full cost breakdown.](../images/posts/quotr-stack-70-apartments-27-excel-export-options.png)

*Figure 27. Excel export options.*

![Quotr marked plans PDF export settings include the page selection and summary order.](../images/posts/quotr-stack-70-apartments-28-marked-pdf-export.png)

*Figure 28. Marked PDF export.*

**On a tight deadline,** [submit drawings and request a Quotr Service quote](https://quotr.ai/service/). Include the fixture schedule, unit mix, latest addenda and bid deadline. Ask the team to check drawing conflicts, unit assignments, multipliers, affected apartments and costs. Agree on deliverables including **marked plans, an editable estimate by layout, pricing assumptions and open questions**.

For help deciding what to keep in-house, see [Quotr Software vs. Quotr Service](https://quotr.ai/blog/quotr-software-vs-service/).
