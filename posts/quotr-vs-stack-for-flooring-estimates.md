---
title: "Quotr vs. STACK for Flooring Estimates: What One Extra Row of Tile Costs Across 200 Hotel Rooms"
description: Compare Quotr and STACK for flooring takeoff, pricing, and change orders using a hotel guest room tile revision and two carpet supply scenarios.
slug: quotr-vs-stack-for-flooring-estimates
pubDate: 2026-12-18
authors:
  - siya-liang
tags:
  - flooring
  - takeoff
  - ai-estimating
  - software-comparison
draft: false
category:
  - software
showOn:
  - industry-insights
bannerImage: ../images/posts/quotr-vs-stack-for-flooring-estimates-10b-quotr-revision-costs.webp
bannerImageAlt: Quotr compares five flooring costs before and after a tile layout change
postBannerImage: ../images/posts/quotr-vs-stack-for-flooring-estimates-10b-quotr-revision-costs.webp
postBannerImageAlt: Quotr compares five flooring costs before and after a tile layout change
---
Authors: [Siya Liang](../authors/siya-liang.md)

Extending the entry tile one row into a model hotel guest room adds tile and underlayment and reduces carpet and pad. Remeasure the transition strip along the new boundary and confirm who supplies the carpet before calculating change-order credits.

This case compares Quotr and STACK across takeoff, scope and pricing, waste and formula review, and estimate revisions. It follows a drawing change through to the quote and shows how carpet supply affects the price difference.

## 01 Use One Measurement Across Multiple Estimate Items

The same net area at the entry feeds two estimate items. It sets the entry tile quantity and contributes to the quantity of acoustic underlayment beneath it.

Before takeoff, both tools use the same finish plan revision and the drawing scale of 1:24. Check a labeled length of 6 ft 3 in. in one direction and the clear entry width of 6 ft 3¾ in. in the other. If a reading differs, check the sheet scale and the measurement endpoints before tracing the area.

Use the threshold and transition details to confirm the metal strip as the tile-to-carpet boundary. Measure tile and carpet by area and the strip by length. Include the closet in entry tile and measure the bathroom curb separately. Underlayment covers the horizontal area beneath the tile. Carpet pad starts on the other side of the strip.

**Quotr** Trace the entry floor once. The entry tile item uses that area directly. The acoustic underlayment item uses the same area plus the horizontal bathroom floor area. Both formulas lead back to the same entry measurement on the plan. Updating that measurement after a boundary change recalculates both linked quantities.

**STACK** Set up takeoffs by area, then link the material items or reuse existing assemblies. If the entry tile and underlayment use the same entry area, check the items assigned to that takeoff and verify that the bathroom assembly also accounts for the underlayment.

*Finish plan for the model hotel guest room*

![Quotr marks the guest room carpet in purple.](../images/posts/quotr-vs-stack-for-flooring-estimates-01-quotr-carpet-takeoff.webp)

*Figure 1. Quotr shows the guest room carpet in purple.*

![The selected entry tile outline in Quotr shows 52.00 square feet.](../images/posts/quotr-vs-stack-for-flooring-estimates-01a-quotr-entry-tile-takeoff.webp)

*Figure 1a. The selected outline in Quotr shows the 52.00 sq ft net entry tile area.*

![STACK displays the guest room takeoffs in different colors.](../images/posts/quotr-vs-stack-for-flooring-estimates-02-stack-flooring-takeoff.webp)

*Figure 2. STACK color-codes the takeoff areas.*

## 02 Build the Scope and Split Carpet Pricing

**Quotr** When the library has no matching assembly, Quotr AI can draft the flooring scope from the finish schedule and threshold details, including finishes, accessories, and installation steps. If the owner supplies the carpet, the AI can split the installed price into carpet supply, pad supply, and installation labor so the totals can be checked before and after the split.

![Unsent English example prompt for drafting the flooring scope.](../images/posts/quotr-vs-stack-for-flooring-estimates-03a-quotr-scope-prompt-en.webp)

*Figure 3a. Unsent example prompt for drafting the full flooring scope.*

![The sent prompt asks Quotr to split carpet pricing into carpet, pad, and installation labor.](../images/posts/quotr-vs-stack-for-flooring-estimates-03b-quotr-sent-instruction.webp)

*Figure 3b. A separate pricing split instruction sent to Quotr AI. Figures 3c and 3d show the labor approval card and the resulting cost breakdown for this instruction.*

![Quotr displays the carpet installation labor proposal and Approve button.](../images/posts/quotr-vs-stack-for-flooring-estimates-03c-quotr-labor-approval.webp)

*Figure 3c. Verify installation hours and cost before selecting Approve.*

![The Quotr cost breakdown shows the unchanged total after splitting carpet, pad, and labor.](../images/posts/quotr-vs-stack-for-flooring-estimates-03d-quotr-carpet-cost-split.webp)

*Figure 3d. The three items total the same amount after the Quotr AI split.*

**Quotr** Figure 3 uses sample rates. Before approval, check the pad material cost and the roughly 3.9 installation hours. The three items still total \$1,168.50 after the split. If the owner supplies only the carpet, deduct the \$701.10 carpet material cost and retain the pad and labor.

![Original Quotr demo estimate with separate carpet, pad, and labor lines.](../images/posts/quotr-vs-stack-for-flooring-estimates-03e-quotr-original-demo-costs.webp)

*Figure 3e. Five items in Quotr’s demo Cost details use sample rates. Carpet supply, pad supply, and labor are separate.*

**STACK** Teams can group material and labor items into assemblies for consistent pricing and reuse items already set up separately. If the library has only a combined price, split it manually, create or copy items, enter units, rates, and conversions, and link them to the takeoff.

![STACK Company Library shows reusable flooring items and assemblies.](../images/posts/quotr-vs-stack-for-flooring-estimates-04-stack-company-library.webp)

*Figure 4. Teams can select existing items and assemblies from the STACK Company Library.*

## 03 Trace Estimate Formulas Back to the Drawing

The table compares net quantities by finish using the same drawing scale and measurement scope defined in Section 01.

The reference quantities were recalculated for this case from vector linework in the same PDF revision, using the same boundaries along the inside faces of walls and deducting column corners and thresholds. A second estimator did not independently verify the reference. Entry tile includes the closet. The bathroom figure covers the horizontal floor, with the curb measured separately. The Quotr and STACK columns show final recorded net quantities.

| **Net floor area (sq ft)** | **Plan reference** | **Quotr** | **Abs. diff.** | **STACK** | **Abs. diff.** |
| --- | ---: | ---: | ---: | ---: | ---: |
| Guest room carpet | 233.85 | 233.70 | 0.15 | 234.25 | 0.40 |
| Entry tile (incl. closet) | 52.13 | 52.00 | 0.13 | 51.90 | 0.23 |
| Bathroom tile (excl. curb) | 29.16 | 29.15 | 0.01 | 29.27 | 0.11 |
| **Total** | **315.14** | **314.85** | **0.29** | **315.42** | **0.74** |

Area error rate = sum of absolute differences by finish ÷ total reference area × 100%. For the final net quantities in this case, Quotr is about 0.09% (0.29 ÷ 315.14) and STACK is about 0.23% (0.74 ÷ 315.14).

**Quotr** Cost details shows the formula, net quantity, waste, and unit for separate material and labor checks. At 233.70 sq ft net plus 10% waste, the theoretical carpet order is 257.07 sq ft. Open the link beside the bathroom tile quantity and follow the two sheet references back to the bathroom floor and curb.

![Original Quotr estimate with net quantities, waste, and units.](../images/posts/quotr-vs-stack-for-flooring-estimates-05-quotr-cost-details.webp)

*Figure 5. Original Quotr estimate details show net quantity, waste, and unit. The highlighted row is carpet and pad.*

![Quotr links the tile quantity to the bathroom floor and curb measurements.](../images/posts/quotr-vs-stack-for-flooring-estimates-06-quotr-quantity-bindings.webp)

*Figure 6. Open the Quotr tile formula to check both measured areas.*

**STACK** Coverage converts measured area to purchase quantity. Materials and labor can use separate formulas. If a new tile changes coverage per carton, update the conversion manually in the estimate worksheet. Update the library separately for future jobs.

![STACK converts a carpet measurement in square meters to purchase units in square feet.](../images/posts/quotr-vs-stack-for-flooring-estimates-07-stack-coverage.webp)

*Figure 7. STACK carpet coverage settings use square meters as the measured unit and square feet as the purchase unit.*

## 04 Recalculate and Review a Drawing Revision

Both tools can recalculate linked quantities using existing formulas. In the 12 sq ft example, tile and underlayment each increase by 12 sq ft. Carpet, pad, and the area used to price installation labor each decrease by 12 sq ft.

**Quotr** In the Measurement panel, select the entry tile and guest room carpet measurements and open their links. Review the tile, carpet, accessories, and labor items on both sides of the boundary.

![Quotr lists the estimate items linked to the selected entry floor measurement.](../images/posts/quotr-vs-stack-for-flooring-estimates-08-quotr-linked-items.webp)

*Figure 8. The Quotr project’s measurement list and linked estimate items. Open a link to see item names, quantities, and units.*

Align the room boundaries on the demolition and finish plans. Use the demolition hatch and notes to check what comes out and what stays. Note 10 in Figure 8c keeps the wood base around the carpet. The hatch covers several types of demolition, so measure existing tile separately. The original tile removal allowance includes the entry floor, bathroom floor, and shower walls, totaling 52.00 + 29.15 + 71.25 = 152.40 sq ft.

Quotr’s built-in AI Agent can help compare the demolition plan, finish plan, and notes. Ask it to list what comes out, what stays, and what needs confirmation, with the relevant sheets and notes, to reduce the need to flip between pages.

![The original demolition plan and the Quotr finish plan are shown side by side.](../images/posts/quotr-vs-stack-for-flooring-estimates-08a-demolition-and-finish-plans.webp)

*Figure 8a. Drawing comparison for scope review. The original demolition plan is at left. The Quotr finish plan shows the same entry and bathroom at right.*

![The Quotr AI Agent reply lists removal and retention items from the demolition drawing.](../images/posts/quotr-vs-stack-for-flooring-estimates-08b-quotr-demolition-scope-reply.webp)

*Figure 8b. Actual reply from Quotr’s built-in AI Agent. It lists removal and retention items from the demolition plan. The finish plan still needs a separate check.*

![The original demolition plan excerpt shows the entry and bathroom, the demolition legend, and a retention note.](../images/posts/quotr-vs-stack-for-flooring-estimates-08c-demolition-plan-and-legend.webp)

*Figure 8c. Original demolition PDF excerpts show the entry and bathroom at left and the demolition legend and retention note at right.*

If the added tile stays within the former carpet area and the removal boundary and rate stay fixed, the projected removal is 152.40 sq ft at \$3.28 per sq ft, for the same \$499.87.

| **Item** | **Original estimate** | **Revised projection** | **Change** |
| --- | ---: | ---: | ---: |
| New entry tile (sq ft) | 52.00 | 64.00 | +12.00 |
| Existing tile removal (sq ft) | 152.40 | 152.40 | 0.00 |
| **Existing tile removal cost (\$)** | **499.87** | **499.87** | **0.00** |

The original estimate includes 9.34 linear ft of transition strip. Remeasure each segment along the new boundary. If total length, installation method, and unit price stay the same, the transition strip cost stays the same.

**STACK** Match the entry door and bathroom partition across the demolition and finish plans. Check the legend and notes for removal and retention. Update the tile and carpet takeoffs, remeasure the transition, and check tile removal separately against the demolition plan. Verify the formulas’ measurement references in the estimate worksheet. For a material substitution, check measured units, purchase units, and coverage (Figure 9).

![STACK tile item details show the measured unit, purchase unit, and coverage rate.](../images/posts/quotr-vs-stack-for-flooring-estimates-09-stack-tile-item.webp)

*Figure 9. STACK item details show the measured unit, purchase unit, and coverage rate.*

## 05 Update the Estimate After a Layout Change

**Quotr** Figure 8 uses linked quantities that recalculate when measurements change. Quotr AI updates five fixed quantities in Figure 10. Use one method per item to avoid double counting.

**1. Find the affected estimate items.** Open the tile and carpet measurement links to identify the materials and labor on both sides of the boundary.

**2. Submit the adjustments together.** Send one instruction for the five fixed quantities in Figure 3e. Add 12 sq ft to tile and underlayment. Reduce the carpet, pad, and installation labor areas by 12 sq ft each.

**3. Approve and check the difference.** Check all five quantities on the approval card. Quotr applies the edits after approval. Verify the \$132 increase per room against the line-by-line changes.

![The Quotr approval card lists five proposed quantity changes.](../images/posts/quotr-vs-stack-for-flooring-estimates-10a-quotr-revision-approval.webp)

*Figure 10a. One Quotr demo approval card shows all five quantity changes.*

![The five-line Quotr demo shows each before-and-after cost and the resulting difference.](../images/posts/quotr-vs-stack-for-flooring-estimates-10b-quotr-revision-costs.webp)

*Figure 10b. At the demo rates, the net increase is \$132 per room when the contractor supplies the carpet.*

**Before the layout change  ·  Figure 3e**

![Quotr demo estimate before the layout change.](../images/posts/quotr-vs-stack-for-flooring-estimates-03e-quotr-original-demo-costs.webp)

**After the layout change  ·  Figure 10c**

![Quotr demo estimate after the layout change, with the revised five-item subtotal.](../images/posts/quotr-vs-stack-for-flooring-estimates-10c-quotr-updated-costs.webp)

*Figure 10c. With contractor-supplied carpet, the five-item demo subtotal rises from \$2,058.80 to \$2,190.80. Figure 5 applies waste to net quantities separately. Figure 10 uses sample rates that include waste, so its waste column is set to 0%.*

The revised projection applies the case’s 12 sq ft change to quantities recalculated from the original plan. The bathroom area stays fixed, and underlayment still combines the horizontal entry and bathroom areas. The After approval column shows the quantities actually approved in the Quotr demo estimate.

| **Net area (sq ft)** | **Original plan** | **Revised projection** | **Original estimate** | **AI target** | **After approval** |
| --- | ---: | ---: | ---: | ---: | ---: |
| Entry tile | 52.13 | 64.13 | 52.00 | 64.00 | 64.00 |
| Carpet, pad, and labor (each) | 233.85 | 221.85 | 233.70 | 221.70 | 221.70 |
| **Tile underlayment** | **81.29** | **93.29** | **81.15** | **93.15** | **93.15** |

The projected and approved entry tile quantities each increase by 12 sq ft and differ by 0.13 sq ft. All five approved quantities match the instruction, and each amount checks out when recalculated. The \$132 per room is the cost of the layout change.

A switch from straight to diagonal installation leaves the net area unchanged. Review layout waste and the labor rate separately. Once those inputs are confirmed, Quotr AI can update the affected items together.

**STACK** For the same additional row of entry tile, adjust the tile and carpet takeoffs. Then check tile, underlayment, carpet, pad, and installation labor. Linked quantities recalculate from their measurements. Update fixed quantities one by one.

The STACK worksheet in this case shows updated values without a side-by-side comparison. Keep the original estimate, compare quantities and costs line by line, and total the differences separately. For diagonal installation, reuse a matching assembly or adjust waste and labor inputs manually.

## 06 How Carpet Supply Affects the Change Order

Confirm who buys the carpet before preparing the change order. If the contractor supplies it, the 12 sq ft reduction earns a \$36 carpet material credit at \$3 per sq ft. If the owner supplies the carpet, the contractor credits only pad and labor.

| **Change item (area × unit rate)** | **Contractor supplies** | **Owner supplies** |
| --- | ---: | ---: |
| Tile and installation (12 × 14) | +168 | +168 |
| Tile underlayment (12 × 2) | +24 | +24 |
| Carpet supply (12 × 3) | −36 | Outside bid scope |
| Carpet pad (12 × 1) | −12 | −12 |
| Carpet installation labor (12 × 1) | −12 | −12 |
| Net increase per room (\$) | 132 | 168 |
| **Net increase across 200 rooms (\$)** | **26,400** | **33,600** |

For owner-supplied carpet, deduct the applicable carpet material cost from each Figure 10 subtotal. That yields \$1,357.70 before the layout change and \$1,525.70 afterward, an increase of \$168 per room.

Using the \$132 contractor-supplied price change for owner-supplied carpet would underquote the change by \$36 per room. If all 200 rooms have the same area change, rates, and supply terms, the shortfall is \$7,200. All amounts exclude markup.

**Quotr** For owner-supplied carpet, tell the AI to “keep the pad and labor credits and leave out the carpet material credit.” Check the approval card for four items.

**STACK** If the assembly lists carpet, pad, and labor separately, select the items that match the supply responsibilities. For a combined price, split out the carpet material cost manually before calculating the difference.

## 07 Summary

STACK’s standard assemblies support reuse and consistent pricing when installation methods are stable and the library is complete. When drawings, installation methods, or supply responsibilities change often, Quotr cuts manual steps in maintaining the scope, tracing measurements, and compiling change-order differences.

- **Draft and price the scope.** If the library lacks a match, AI can use the drawings to draft the scope and separate finishes, accessories, and labor, reducing manual item setup and price splitting.
- **Reuse measurements and trace formulas.** One takeoff can feed several estimate items. Shared materials like underlayment can reference the relevant areas, and formulas link back to the drawing for checks on boundaries, waste, and units.
- **Trace drawing changes.** Open linked estimate items from the revised area and check both sides of the boundary to see which materials and labor update and which need a separate review.
- **Review edits and cost changes together.** Submit multiple edits in one AI instruction, check quantities and costs before approving, and review the price difference by line. Separate carpet, pad, and labor items make it easier to verify credits when supply responsibilities change.

Use [Quotr’s flooring estimating software](https://quotr.ai/software/trades/flooring/) to select the changed area and check linked material and labor costs.

For estimator review, [request a Quotr estimating service quote](https://quotr.ai/service/) with the finish and demolition plans, owner-supplied materials, room mix, and deadline. The review covers boundaries, demolition quantities, and supply responsibilities. Check formulas in the editable project, scope in the marked PDF, and price differences in Excel.

For more detail, [compare Quotr software and estimating services](https://quotr.ai/blog/quotr-software-vs-service/).
