---
title: Quotr vs STACK for Flooring Estimates
description: A Quotr estimator compares how Quotr and STACK handle flooring changes
  and shows how review time can vary across 200 hotel rooms.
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
bannerImage: ../images/posts/quotr-vs-stack-for-flooring-estimates-10b-quotr-revision-costs.jpg
bannerImageAlt: Quotr compares five flooring costs before and after a tile layout change
postBannerImage: ../images/posts/quotr-vs-stack-for-flooring-estimates-10b-quotr-revision-costs.jpg
postBannerImageAlt: Quotr compares five flooring costs before and after a tile layout change
---
Authors: [Siya Liang](../authors/siya-liang.md)

**One more row of tile. Which costs change?**

Suppose the designer extends the entry tile one row farther into a hotel guest room. That means more tile and less carpet. What happens to the acoustic underlayment and carpet pad? If the metal transition strip moves, does it get any longer?

As an estimator at Quotr, I start by selecting the area that changed on the plan. I can see which line items use that measurement. When I review the bid, I can also follow a line item’s formula back to the drawing and show exactly what the quantity covers.

## Using one measurement in several line items

In both Quotr and STACK, I set the drawing scale, measure carpet and tile by area, and measure transitions by length. The entry and bathroom use different tiles over the same acoustic underlayment. In Quotr, I measure each floor once, link it to its tile item, and add both measurements in the underlayment formula. I don’t have to trace either area twice.

*Hotel model room finish plan*

![Quotr highlights the guest room carpet in purple.](../images/posts/quotr-vs-stack-for-flooring-estimates-01-quotr-carpet-takeoff.jpg)

*Figure 1. Quotr highlights the guest room carpet in purple.*

![STACK shows each takeoff in a different color.](../images/posts/quotr-vs-stack-for-flooring-estimates-02-stack-flooring-takeoff.jpg)

*Figure 2. STACK shows each takeoff in a different color.*

## Drafting the scope and splitting carpet costs with Quotr AI

Even before I have a matching assembly in my library, I can ask [Quotr AI](https://quotr.ai/prompt-library) to list materials and installation tasks from the finish schedule and threshold details. If the owner wants to supply the carpet, I can follow up in plain English and ask AI to split the installed price into carpet, pad and labor without changing the total.

![Use the finish schedule and threshold details to draft the flooring scope for this guest room. List carpet, pad, tile, acoustic underlayment, and transitions separately. Include installation steps for each item. If the drawings don’t say who supplies an item, flag it for review.](../images/posts/quotr-vs-stack-for-flooring-estimates-03a-quotr-scope-prompt-en.jpg)

*Figure 3a. A draft prompt for the flooring scope.*

![The sent message asks Quotr AI to split the installed carpet price into carpet, pad and labor without changing the total.](../images/posts/quotr-vs-stack-for-flooring-estimates-03b-quotr-sent-instruction.jpg)

*Figure 3b. The request I sent to split the installed price.*

![The Quotr AI approval card shows 233.7 SF of carpet installation, 3.9 hours and $233.70.](../images/posts/quotr-vs-stack-for-flooring-estimates-03-quotr-ai-agent.jpg)

*Figure 3c. I check labor hours and cost before approval.*

![Quotr AI splits $1,168.50 into $701.10 of carpet, $233.70 of pad and $233.70 of labor.](../images/posts/quotr-vs-stack-for-flooring-estimates-03b-quotr-carpet-cost-split.jpg)

*Figure 3d. The three lines add up to the original price.*

Figure 3 uses sample rates. Before clicking Approve, I checked the pad cost and the 3.9 hours allowed for installation. The three lines still totaled $1,168.50. I could now deduct $701.10 for the owner-supplied carpet while keeping the pad and labor in my bid.

![Quotr’s Cost details now lists carpet, pad and installation separately in the five-line example.](../images/posts/quotr-vs-stack-for-flooring-estimates-03c-quotr-applied-costs.jpg)

*Figure 3e. Quotr’s Cost details now lists carpet, pad and installation separately in the five-line example.*

In STACK, I can reuse [Assemblies](https://support.stackct.com/hc/en-us/articles/47345427117715-What-is-an-Assembly) that already separate material and labor Items. If my library has only a bundled price, I split it manually. I [create or copy items](https://support.stackct.com/hc/en-us/articles/47345418272019-Create-Edit-or-Delete-Custom-Items), enter their units, prices and coverage, then attach them to the takeoff.

![STACK’s Company Library lets estimators choose existing Items and Assemblies.](../images/posts/quotr-vs-stack-for-flooring-estimates-04-stack-company-library.jpg)

*Figure 4. STACK’s Company Library lets estimators choose existing Items and Assemblies.*

## Tracing a quantity back to the drawing

In Quotr’s Cost details view, I check the formula, net quantity, waste allowance and unit side by side. For example, 233.70 SF of carpet plus 10% waste gives me 257.07 SF before I check roll width, seams and ordering units. If the crew charges by installed area, I price labor on the original 233.70 SF.

![Quotr’s Cost details shows net quantities, waste and units. The carpet and pad line is highlighted.](../images/posts/quotr-vs-stack-for-flooring-estimates-05-quotr-cost-details.jpg)

*Figure 5. Quotr’s Cost details shows net quantities, waste and units. The carpet and pad line is highlighted.*

Why don’t bathroom tile and underlayment match? I click the link beside the tile quantity and follow the two page references to the bathroom floor and shower curb. The curb gets tile, but the acoustic underlayment stops at the floor. I check that its formula adds just the entry and bathroom floor areas.

![Quotr’s Bindings panel shows the two areas included in the tile quantity.](../images/posts/quotr-vs-stack-for-flooring-estimates-06-quotr-quantity-bindings.jpg)

*Figure 6. Quotr’s Bindings panel shows the two areas included in the tile quantity.*

STACK uses a [coverage rate](https://support.stackct.com/hc/en-us/articles/47345394808851-What-is-an-Item-TE) to convert measured area to purchase units. Materials and labor can have separate formulas. If a new tile covers fewer square feet per carton, I have to adjust that rate manually. An edit in the [Estimate Worksheet](https://support.stackct.com/hc/en-us/articles/47345589406739-Estimate-Worksheet-Overview-TE) affects the current estimate. To reuse the rate, I also update the library item.

![The carpet item in STACK converts measured square meters to square feet for purchasing.](../images/posts/quotr-vs-stack-for-flooring-estimates-07-stack-coverage.jpg)

*Figure 7. The carpet item in STACK converts measured square meters to square feet for purchasing.*

## What updates automatically when the plan changes?

When the plan changes, I select the entry floor in Quotr’s Measurement panel and click the link on the right to see which line items use that area. I do the same for the carpet. That gives me the materials and labor to review on both sides of the transition.

![Quotr lists linked estimate items with their quantities and units.](../images/posts/quotr-vs-stack-for-flooring-estimates-08-quotr-linked-items.jpg)

*Figure 8. Quotr lists linked estimate items with their quantities and units.*

Once I update the boundaries, both Quotr and STACK recalculate linked quantities using their existing formulas. The tile and acoustic underlayment areas grow. The carpet, pad and installation quantities fall. If the transition strip simply shifts position, its length stays the same.

I check new flooring against the finish plan and removals against the demolition plan. If the removal scope and rates stay the same, so does the demolition cost. I also check how the measured area converts to the supplier’s purchase units.

![STACK shows the measured unit, purchase unit and coverage rate for the tile.](../images/posts/quotr-vs-stack-for-flooring-estimates-09-stack-tile-item.jpg)

*Figure 9. STACK shows the measured unit, purchase unit and coverage rate for the tile.*

## How I save time on flooring revisions with Quotr

**1. Find affected items on the plan.** When the entry tile extends one row farther, I open the links for both tile and carpet. I can see the materials and labor on each side of the boundary without searching the entire estimate.

**2. Update related items in one request.** For the five fixed quantities in Figure 3e, I asked Quotr AI to add 12 SF each to tile and underlayment and deduct 12 SF each from carpet, pad and installation. If the pattern changes to diagonal and STACK has no matching assembly, I manually [adjust the assembly inputs](https://support.stackct.com/hc/en-us/articles/47345624179347-Add-or-Remove-Items-and-Assemblies-in-the-Estimate-Worksheet). In Quotr, I ask AI to update both waste and labor rates at once.

**3. Review quantities and costs together.** Before approval, I check all five proposed quantities against the originals on one card. After approval, AI shows how each line contributes to the $132 increase per room. I can skip building a separate comparison table.

![Tile and underlayment gain 12 SF each. Carpet, pad and installation each lose 12 SF.](../images/posts/quotr-vs-stack-for-flooring-estimates-10a-quotr-revision-approval.jpg)

*Figure 10a. Five edits on one approval card.*

![Quotr shows the five costs before and after the change, from $2,058.80 to $2,190.80.](../images/posts/quotr-vs-stack-for-flooring-estimates-10b-quotr-revision-costs.jpg)

*Figure 10b. Replacing 12 SF of carpet with tile adds $132 per room.*

![After approval, the subtotal in Cost details rises from $2,058.80 to $2,190.80.](../images/posts/quotr-vs-stack-for-flooring-estimates-10c-quotr-updated-costs.jpg)

*Figure 10c. Sample rates include waste. Each square foot adds $14 for installed tile and $2 for underlayment, less $5 for carpet, pad and labor. The subtotal rises from $2,058.80 to $2,190.80 per room, an increase of $26,400 across 200 rooms before markup.*

Suppose revising a typical guest room estimate takes **10 minutes** less in Quotr than in STACK. If 200 rooms share five layouts and I revise one estimate per layout, I save **50 minutes**. If all 200 rooms require individual revisions, I save **33 hours 20 minutes**.

## The takeaway

STACK’s standard assemblies save time when the work repeats and the library is ready. When plans or supply responsibilities change often, I prefer Quotr. AI helps me draft the scope and separate material and labor costs. I can find the affected items on the plan, check each formula, then ask AI to update the items together and show the price difference.
