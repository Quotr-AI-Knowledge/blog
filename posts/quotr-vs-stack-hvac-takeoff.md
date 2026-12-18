---
title: "Quotr vs. STACK for HVAC Takeoff: I Added a Foot of Duct. What Changed in My Estimate?"
description: I priced the same room in Quotr and STACK, then extended a duct run
  by about a foot in both tools to compare duct, wrap, and hanger costs.
slug: quotr-vs-stack-hvac-takeoff
pubDate: 2026-12-17
authors:
  - yu-wang
tags:
  - hvac
  - takeoff
  - software-comparison
  - ai-estimating
  - estimating
draft: true
category:
  - software
showOn:
  - industry-insights
bannerImage: ../images/posts/quotr-vs-stack-hvac-takeoff-duct-markup.png
bannerImageAlt: Marked supply duct runs and the formulas for sheet metal, wrap, and hangers
postBannerImage: ../images/posts/quotr-vs-stack-hvac-takeoff-duct-markup.png
postBannerImageAlt: Marked supply duct runs and the formulas for sheet metal, wrap, and hangers
---
Authors: [Yu Wang](../authors/yu-wang.md)

I’m an estimator at Quotr. While pricing the room below, I extended the supply duct on the right by about a foot. I knew I’d need more sheet metal and duct wrap. But would I have to buy another hanger?

It’s easy to miss something on a change this small. I price sheet metal by the pound and wrap by the square foot. For hangers, I check the spacing. One line changed on the plan, but I had three line items to check.

## Same diffuser, different run

This room has three supply diffusers. Look at the two in the close-up. Both deliver 200 CFM. The one on the left has a short, straight run. The branch on the right comes off the main at an angle, then turns through an elbow. The diffusers cost the same. The ductwork serving them doesn’t.

![Room plan and enlarged views of two 200 CFM branches](../images/posts/quotr-vs-stack-hvac-takeoff-room-plan.png)

*Figure 1. The room at left and a closer look at the two 200 CFM branches at right.*

I worked through the same room in Quotr and STACK, from finding the right sheet to measuring ductwork and building the estimate. Then I extended the diagonal in each tool to see which costs changed.

## Finding the right sheet by room number

The same room shows up three times in the mechanical set. I wanted the view where I could read the duct sizes and follow each branch.

I gave Quotr’s AI Agent the room name and number and asked where to find the air device legend and equipment schedules.

![Quotr AI Agent finds the enlarged plan on PDF page 15](../images/posts/quotr-vs-stack-hvac-takeoff-sheet-search.png)

*Figure 2. The Agent found the floor plan, the enlarged plan, and the composite plan.*

Normally I’d start with the sheet index, find the room on the floor plan, then follow the callout to the enlarged view. The Agent pointed me straight to page 15. I could even see where the branch on the right turned.

By the time I opened STACK, I already knew to go to page 15.

The lobby is right next door. Before I started tracing, I wanted to make sure I was picking up only the ductwork serving this room.

## What goes in the takeoff?

I boxed in the room and asked the Agent, “Follow the outside air, supply air, and return air serving just this room. What do I measure, what do I count, and what do I need to look up in the equipment schedules?”

![Agent takeoff checklist for outside, supply, and return air](../images/posts/quotr-vs-stack-hvac-takeoff-scope-checklist.png)

*Figure 3. The Agent grouped the work by system and flagged what to measure, count, or look up.*

### Three branches, one damper callout

The Agent identified three supply branches and flagged the volume dampers. I could find only one V.D. (TYP.) callout, next to the 200 CFM diffuser at the lower right.

The abbreviations on the first mechanical sheet confirmed that V.D. means volume damper and TYP. means typical. Did that include the other two branches? I checked the general notes on the same sheet.

Note 11 calls for a volume damper in each branch serving a diffuser or register.

![Mechanical General Note 11 requires a volume damper in every branch serving a diffuser or register](../images/posts/quotr-vs-stack-hvac-takeoff-damper-note.png)

The Agent can count dampers by branch. Before I send out a bid, I verify the count on the plan.

## What would two missed dampers cost?

I traced back from each diffuser. The 300 CFM diffuser at the top has its own 9-inch branch. Each of the two 200 CFM diffusers below has an 8-inch branch. That’s three branches, one damper apiece.

![Three numbered supply branches and the original V.D. (TYP.) callout](../images/posts/quotr-vs-stack-hvac-takeoff-three-dampers.png)

*Figure 3A. Orange marks the original V.D. (TYP.) callout. I numbered the three branches in green.*

In STACK, I created a Count takeoff called Volume Damper and clicked once on each branch. The takeoff list showed 3 EA.

At $124.77 for material and $48.69 for installation per damper, counting only the one callout would have left $346.92 out of my bid for this room alone, before markup.

I’d leave all three marks on the client’s PDF. Next to the 3 EA in the estimate, I’d add “One per supply branch per Mechanical General Note 11.” That way, the client can check the count against the drawing.

## How I asked the Agent to build the estimate

Once I’d confirmed the scope, I stayed in the same chat and asked the Agent to create the line items in Estimate using my pricing rules.

![Quotr estimate with 32 initial HVAC line items](../images/posts/quotr-vs-stack-hvac-takeoff-initial-items.png)

*Figure 4. The Agent started with 32 line items. It split the round rigid duct by diameter, measured in linear feet (LF) and priced by the pound.*

### By the pound, by the foot, or by the piece?

I asked for rigid duct by system, shape, and size, priced by the pound. I wanted flex by the foot, elbows, transitions, and diffusers by the piece, and separate lines for wrap and hangers. For the fan coil unit and outside air fan, I included installation labor only.

![Two separate diffuser sizes before measurements are linked](../images/posts/quotr-vs-stack-hvac-takeoff-estimate-lines.png)

*Figure 5. Before I linked the measurements, the two diffuser sizes were already separate. The 1s in the quantity column are placeholders.*

After review, I had 31 items. Once I confirmed the outside air duct and elbow were both 7 inches, I kept the 7-inch entries and deleted the two with sizes marked TBD. I also gave the 8-inch supply duct its own wrap and hanger lines so I could track those costs.

In STACK, I started with the three diffusers. Before I could count them, I had to separate the two sizes.

## How many takeoffs do I need for three diffusers?

I chose Count under New Takeoff, renamed Count 1 to Ceiling Diffuser, and added 200 CFM and the 8-inch neck size. I clicked Start Measuring and marked the two lower diffusers. The 300 CFM diffuser has a 9-inch neck, so I created a second Count.

![STACK diffuser count settings and takeoff list, side by side](../images/posts/quotr-vs-stack-hvac-takeoff-diffuser-count-takeoffs.png)

*The setup for the first diffuser size is on the left; the room’s takeoff list is on the right. I set up 7 Linear and 17 Count takeoffs, traced 15 segments, and marked 22 locations.*

With ductwork, the names matter even more. If the list just says “8-inch,” am I picking rigid duct priced by the pound or flex priced by the foot? In Quotr, the Agent had already made that distinction in the item names.

## Three duct segments, one measurement

After setting the scale, I traced the 8-inch rigid supply duct in orange. There’s a diagonal run and a horizontal run on the right, plus a short piece on the left. In Quotr, all three feed the same measurement, L6.

![Three orange duct segments feed L6 for duct, insulation, and hangers](../images/posts/quotr-vs-stack-hvac-takeoff-duct-markup.png)

*Figure 6. Orange marks the 8-inch rigid supply duct; purple marks flex. All three formulas on the right use L6.*

### What about that short piece on the left?

I linked L6 to the estimate, traced the two pieces on the right, then used the same markup tool on the left. Quotr added the short piece to L6 and updated all three formulas. I only had to link them once.

The purple flex is also 8 inches in diameter. I measured it separately so it wouldn’t count toward the sheet metal weight.

In STACK, one Linear takeoff also covered all three pieces. The elbow on the right took a little more care.

On my first pass, the endpoint snapped to the duct wall. I didn’t see the line was off until I zoomed in. I turned off snapping and retraced the centerline, stopping on either side of the elbow. To count the fitting, I switched from Linear to Count, picked the 8-inch elbow, and clicked the bend.

In Quotr, the Agent had already listed the elbows by size. When I got to the bend, I could pick the right line item and keep going.

## One length gives me duct weight, wrap, and hangers

I used to enter the footage in Excel to get the sheet metal weight. When I opened the formula bar in Quotr, the Agent had already filled in L6 × 1.9. Where did the 1.9 come from?

![L6 linked to the Quotr duct, wrap, and hanger formulas](../images/posts/quotr-vs-stack-hvac-takeoff-duct-formulas.png)

*Figure 7. The duct weight formula is at the top. The hanger and wrap formulas below use the same L6.*

### How much sheet metal is in a foot of duct?

A foot of 8-inch round duct has about 2.09 square feet of surface area (π × 8 ÷ 12). That’s my wrap factor. The 26-gauge sheet metal I used here weighs 0.906 lb per square foot, which works out to about 1.90 lb per linear foot of duct.

### How many hangers do I need?

At one hanger every 8 feet, a 12.6-foot run gives me 12.6 ÷ 8 = 1.575. I round up to two hangers.

In STACK, I set up three library items and linked them to the same Linear takeoff. I entered 190 lb per 100 feet for duct, 2.09 square feet per foot for wrap, and one hanger per 8 feet.

![STACK item setup, using one hanger per eight feet and 11.83 feet before waste](../images/posts/quotr-vs-stack-hvac-takeoff-stack-initial-linear.png)

*STACK initially showed 11.83 feet of duct. Dividing by 8 gives 1.48 hangers before waste.*

## An extra foot of duct added $49.26

I dragged the endpoint of the diagonal. Its label went from 5′6″ to 6′6″. The horizontal run stayed at 4′5″, and the unit prices didn’t change.

![Quotr before and after: diagonal duct label changes from 5 feet 6 inches to 6 feet 6 inches](../images/posts/quotr-vs-stack-hvac-takeoff-revised-run.png)

*Figure 8. Only the diagonal changed. The horizontal run and short piece on the left stayed put.*

Divide the added 1.95 lb by 1.9 lb per foot and you get about 1.03 feet. The extra 2.13 sq ft of wrap works out to 1.02 feet. The plan shows whole inches, and the estimate displays rounded figures, so the last digit can vary.

![Quotr duct and duct wrap cost details before and after the revision](../images/posts/quotr-vs-stack-hvac-takeoff-cost-change.png)

*Figure 9. Duct and wrap went from $559.00 to $608.26. Quantities below are net. Costs include waste.*

| Line item | Before | After | Increase |
| --- | --- | --- | --- |
| 8″ supply duct | 22.14 lb $393.39 | 24.09 lb $428.13 | $34.74 |
| Duct wrap | 24.27 ft² $165.61 | 26.40 ft² $180.13 | $14.52 |

For the wrap, about 12.63 feet × 2.09 gives me 26.40 sq ft. Adding 10% waste brings that to 29.04 sq ft. At $0.92 per square foot, that’s $26.72 in material. With $153.41 in labor, the total comes to $180.13, up $14.52.

The duct added $7.18 in material and $27.56 in labor. With the $14.52 for wrap, that brings the increase to $49.26.

I still needed two hangers. So why did STACK add $5.42 for hangers? I opened the estimate to see what changed.

## Can I check the price without leaving the plan?

In Quotr, I selected the diagonal on the left. The estimate on the right highlighted the line items tied to that run.

![Quotr shows marked duct and highlights related estimate rows on the same screen](../images/posts/quotr-vs-stack-hvac-takeoff-quotr-plan-estimate.png)

*Figure 9A. The plan and estimate share one screen. Row 6 is hangers. Row 8 is wrap.*

Rows 7 and 8 both say duct insulation. The highlight tells me the 8-inch run is on row 8, at $180.13. I can check the size and length without losing my place.

### In STACK, I switch to the Worksheet

![STACK plan beside the project Totals panel showing $5,954 in base costs](../images/posts/quotr-vs-stack-hvac-takeoff-stack-plan-totals.jpg)

*Figure 9B. The same supply duct in STACK. The $5,954 in the Totals panel is the base cost for the entire project.*

Cost Types breaks out material and labor for the project. To see the wrap for this run, I clicked Go to Estimate, opened the Worksheet, and found the insulation line under the 8-inch supply duct.

![Go to Estimate button in STACK](../images/posts/quotr-vs-stack-hvac-takeoff-stack-go-to-estimate.jpg)

I found it at $180.11, just two cents less than in Quotr. The bigger difference for me came when I wanted to adjust the endpoint again. In STACK, I had to switch back to Plans & Takeoffs and zoom in on the elbow. In Quotr, the elbow was still right there.

## Does one more foot mean another hanger?

I allowed one hanger every 8 feet and rounded up to whole hangers in Quotr. At just under 12 feet, I needed two. At nearly 13 feet, I still needed two. My hanger cost stayed the same.

![The STACK diagonal run before and after the endpoint moved](../images/posts/quotr-vs-stack-hvac-takeoff-stack-duct-before-after.png)

*Figure 9C. STACK, sheet MS2-301, scale ¼″ = 1′. I extended only the diagonal.*

In STACK, I set the item to one hanger per 8 feet. The measured duct length went from 11.63 to 12.64 feet. With 10% waste, STACK priced 1.74 hangers instead of 1.60. That added $5.42.

**Before: 11.63 LF**

![STACK before: 11.63 feet, 10% waste, 1.60 priced hangers at $62.86, $621.54 group subtotal](../images/posts/quotr-vs-stack-hvac-takeoff-stack-hanger-pricing-before.png)

**After: 12.64 LF**

![STACK after: 12.64 feet, 10% waste, 1.74 priced hangers at $68.28, $675.17 group subtotal](../images/posts/quotr-vs-stack-hvac-takeoff-stack-hanger-pricing-after.png)

*Figure 9D. Below each group subtotal are hangers, wrap, and duct. The table shows net weight and area.*

| Before → after | Quotr | STACK | Unit |
| --- | --- | --- | --- |
| Net duct weight | 22.14 → 24.09 | 22.10 → 24.02 | lb |
| Net wrap area | 24.27 → 26.40 | 24.31 → 26.41 | ft² |
| Hangers needed | 2 → 2 | 2 → 2 | EA |
| Duct + wrap increase | +$49.26 | +$48.22 | USD |
| Hanger cost increase | $0.00 | +$5.42 | USD |
| Total increase | +$49.26 | +$53.63 | USD |

*STACK’s group subtotal rose from $621.54 to $675.17. The individual line increases add up to a penny more.*

The endpoints differed slightly. STACK’s increase was $1.04 lower for duct and wrap alone, but $4.37 higher (about 9%) with hangers.

The estimate added hanger cost by the foot, even though the crew needed no extra hanger or labor.

## What goes into the price of two diffusers?

The two 200 CFM diffusers cost $93.98 each in material, or $187.96 for the pair. At half an hour apiece, I allowed one hour of installation labor.

![Quotr markup settings and material and labor figures for two diffusers](../images/posts/quotr-vs-stack-hvac-takeoff-diffuser-cost.png)

*Figure 10. Quotr’s markup settings at left and the exported cost breakdown for both diffusers at right.*

### I count the diffusers together and price the branches separately

I priced the extra length on the right under rigid duct and the elbow under fittings. That way, I can revise the branch without touching the labor to install the diffuser.

On other jobs, I’ve converted fitting counts to sheet metal weight, added waste, and priced the fittings by the pound. Here I priced elbows, branch fittings, and transitions by the piece. If a fitting changes, I know which line to check.

### What if the labor rate changes before bid day?

Say I get a new labor price for rigid supply duct. I can tell the Quotr Agent exactly where to apply it and what to leave alone.

> “Set waste to 10% for rigid supply duct and duct wrap. Change the labor rate for rigid supply duct to $13 per pound. Leave material prices, diffuser counts, and equipment installation costs alone.”

I’d spot-check the 8-inch duct, then verify the diffuser counts and equipment installation costs stayed the same.

In the STACK Worksheet, I edit Waste % and the Unit Cost column under Labor. One row is quick. To change every diameter, I have to pick out the rigid supply duct rows among the wrap and hanger lines.

## Putting a price on those two diffusers in STACK

The STACK takeoff list showed 2 EA. I opened the Count, clicked the plus sign next to Items and Assemblies, and searched the standard library for “diffuser.” The only hit was a light fixture. The word “diffuser” referred to the fixture’s lens.

![STACK standard library search for diffuser returns a light fixture](../images/posts/quotr-vs-stack-hvac-takeoff-library-search.png)

*My search for “diffuser” turned up a result under Electrical.*

I created an HVAC library and used the item list I’d reviewed in Quotr to enter the airflow, neck sizes, conversion factors, and unit costs.

![Custom 200 CFM diffuser item with one unit purchased per diffuser counted](../images/posts/quotr-vs-stack-hvac-takeoff-item-coverage.png)

*For a diffuser, one count on the plan equals one unit to purchase.*

Once I’d created the item, I went back to the Count and added it. At $93.98 for material and $67.93 for labor per diffuser, the pair came to $323.82.

I can reuse that item on the next job. If the specs change, I’ll need to fill in any gaps in the library. When I’m looking at an unfamiliar system, I’d rather have Quotr’s Agent start the list from the plans.

## Which runs make up those 12.6 feet?

Page 2 of Quotr’s marked-up PDF has the plan above the quantities. I can follow the orange lines from the diagonal to the horizontal run and pick out the short piece on the left.

![Quotr export with the plan and matching quantities: 12.6 LF of rigid duct and 3.8 LF of flex](../images/posts/quotr-vs-stack-hvac-takeoff-quotr-pdf.png)

*Figure 11. Two details from the same page. Orange is 12.6 LF of rigid duct. Purple is 3.8 LF of flex.*

In STACK, I chose Full Sheet and checked Takeoffs and Annotations. The color PDF showed the two diffusers and all three duct segments. The PDF didn’t include a quantity table. To show quantities on the drawing itself, I could add a Legend before printing.

![STACK color takeoff export with duct segments and counted diffusers](../images/posts/quotr-vs-stack-hvac-takeoff-stack-pdf.png)

*Detail from STACK’s PDF. Navy is rigid duct, green is flex, and the dark teal checks mark the diffusers.*

I opened the quantity report from STACK’s Reports tab beside the plan. It shows my original 11.83 feet. I adjusted the endpoints to 11.63 feet before extending the run. Quotr’s PDF shows the revised length of 12.6 feet.

![STACK quantity report showing 11.83 feet of 8-inch rigid round duct on the initial takeoff](../images/posts/quotr-vs-stack-hvac-takeoff-quantity-report.png)

*STACK’s quantity report shows length. The wrap and hanger calculations are in the estimate.*

## Why does $323.82 show up twice in Excel?

For quantities alone, I’d use STACK’s Takeoff Quantity export. It gives me one row per takeoff, 24 in all, ready for my template. To check costs, I also exported the Worksheet from Estimate.

I looked up the two 200 CFM diffusers. There they were on row 3, and again on row 4. Both rows showed a quantity of two and a subtotal of $323.82.

Look at the column headers. Row 3 is the Group subtotal. Row 4 lists the same pair under Item Name. If I summed the entire Subtotal column, I’d charge for four diffusers.

| STACK row | Group | Item Name | Qty | Subtotal |
| --- | --- | --- | --- | --- |
| 3 | 200 CFM diffuser |  | 2 EA | $323.82 |
| 4 |  | 200 CFM diffuser | 2 EA | $323.82 |

I filter for rows with an Item Name before moving anything into my template. This room had 24 group rows and 34 detail rows. Under the 8-inch duct alone, I found separate charges for hangers, wrap, and sheet metal.

### What if the client wants labor and material broken out?

My STACK export gives me unit costs. To get separate totals, I multiply the purchase quantity by each rate. In Quotr’s Current View export, both totals are already on the same row.

| Quotr item | Qty | Hours | Material | Labor | Total |
| --- | --- | --- | --- | --- | --- |
| 200 CFM diffuser | 2 EA | 1.00 h | $187.96 | $135.86 | $323.82 |

The diffuser prices match down to the penny. I’d send the Quotr breakdown because I can skip the filtering and two extra formulas.

## How much time would I set aside for this room?

I traced 15 segments and marked 22 locations. I’d allow three minutes for that in either tool. Most of the work is looking up prices, setting up items, and linking them to lengths and counts.

From plan review through final checks and export, I’d budget 10 to 15 minutes in Quotr. In STACK, I’d allow 25 to 35 minutes with a stocked library or 40 to 60 minutes starting from scratch.

| Time budget (minutes) | Quotr | STACK New library | STACK Existing library |
| --- | --- | --- | --- |
| Review plans and scope | 1–2 | 3–5 | 3–5 |
| Set up items and check sizes | 2–3 | 5–8 | 5–8 |
| Build library and set conversions | — | 15–25 | — |
| Trace runs and count items | 3 | 3 | 3 |
| Check and enter prices; link formulas | 2–4 | 10–13 | 10–13 |
| Extend duct and check costs | 1 | 1–2 | 1–2 |
| Review and export PDF and Excel | 1–2 | 3–4 | 3–4 |
| Total (minutes) | 10–15 | 40–60 | 25–35 |

### How much work can I reuse on the next bid?

Even one 8-inch run needs three calculations. Duct goes by weight, wrap by area, and hangers by spacing. Each has its own material and labor rates.

Quotr’s Agent builds the list with suggested unit prices. The two to three minutes I allow for setup include reviewing the first 32 items and trimming the list to 31. I’d give myself another two to four minutes to verify prices and link the formulas.

I built 30 items in STACK for this room. Allowing 30 to 50 seconds per item for names, units, and conversions puts setup at 15 to 25 minutes. I can skip that step the next time the specs match.

I did the Quotr takeoff first, so I already had the page number and reviewed item list when I opened STACK. The table assumes I’d start on the same sheet with unit prices handy in either tool. I’d budget extra time for supplier quotes.

## Doing your own HVAC takeoff?

The next time a revised set lands on my desk, I’ll open Quotr first. When the plans have changed a few times and the bid is due soon, I want the plan and the estimate side by side.

In [Quotr Software for HVAC](https://quotr.ai/software/trades/hvac/), draw a box around one room and ask the Agent to list the branches and suggest unit prices. Check the rates and conversion factors, then link the duct, wrap, and hangers to one length.

Drag an endpoint and watch which lines change. Here, the duct and wrap added $49.26, and the crew still needed two hangers. If the client asks about the increase, I can point to the run and walk through each charge.

## Bid due soon and everyone’s tied up?

Send the latest plans and your bid deadline to [Quotr Estimating Service](https://quotr.ai/service/). If you only need a partial takeoff update, include the revised sheet numbers and tell us which areas or systems to cover.

Before we send the estimate back, we check the scope against the drawings. Take the lone V.D. (TYP.) callout. Checking all three branches against Note 11 keeps two dampers from slipping out of the bid.

We also check for double counting. Those two $323.82 rows covered the same pair of diffusers. Only one belongs in the total.

You’ll get a marked-up PDF, an Excel estimate with quantities and costs, and an editable Quotr project. When the next revision comes in, you can pick up where we left off.

## References

- [Create Custom Items](https://support.stackct.com/hc/en-us/articles/47345418272019-Create-Edit-or-Delete-Custom-Items)
- [Create Takeoffs and Item Formulas](https://support.stackct.com/hc/en-us/articles/47342466736787-Create-Takeoffs-TE)
- [Estimate Worksheet Data Explained](https://support.stackct.com/hc/en-us/articles/47345800517139-Estimate-Worksheet-Data-Explained)
- [Takeoff Toolbar and Print](https://support.stackct.com/hc/en-us/articles/49877216095123-Takeoff-Toolbar-TE)
