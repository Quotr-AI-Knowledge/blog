---
title: "I Added a Foot of Duct. What Changed in My Estimate? | Quotr vs. STACK for HVAC Takeoff"
description: I priced the same room in Quotr and STACK, then added a foot of duct
  in Quotr to see what changed in the sheet metal, insulation, and hanger costs.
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

One thing I dread about pricing ductwork is entering the same length three times. I need it for the weight of the sheet metal, again for the square footage of duct wrap, and once more for the hanger count. Then a revised drawing comes in, and I get to do it all over again.

This time, I had Quotr’s AI Agent read the plans and build my line items. I used one length in three formulas. When I stretched a run of duct by a foot, the material and labor costs for both the duct and the wrap updated together. I never opened Excel or remeasured the insulation.

## One room, three diffusers, two ways to do the takeoff

Look at the two ceiling diffusers at the bottom of the plan. Both are rated at 200 CFM. A short, straight run feeds the one on the left. To reach the one on the right, the duct branches off the main, runs diagonally, then turns a corner. Counting the diffusers is easy. What’s each branch going to cost?

![Figure 1. The full room plan (left) and a closer look at the two 200 CFM branches (right).](../images/posts/quotr-vs-stack-hvac-takeoff-room-plan.png)

*Figure 1. The full room plan (left) and a closer look at the two 200 CFM branches (right).*

I took off the same room in Quotr and STACK to see how much I’d have to do by hand. I had two questions going in. How much work would it take to turn the plan into a list of line items? And if I changed a measurement, how much of the estimate would I have to update myself?

## Finding the right mechanical plan in Quotr

The same room shows up three times in the mechanical set. Finding the right floor only gets me so far. I need a view where I can read the duct sizes and follow each branch.

I gave Quotr’s AI Agent the room name and number and asked where to find the air device legend and equipment schedules. It found the room on the floor plan, the enlarged plan, and the composite plan.

![Figure 2. Of the three views the Agent found, the enlarged plan gave me the clearest look at both runs.](../images/posts/quotr-vs-stack-hvac-takeoff-sheet-search.png)

*Figure 2. Of the three views the Agent found, the enlarged plan gave me the clearest look at both runs.*

The floor plan showed me where the room was. To measure the duct runs, I needed the enlarged plan. Normally, I’d start with the sheet index and follow the callout on the floor plan. The Agent gave me the page number, so I went straight to page 15.

That gave me a head start in STACK. Since I’d done the takeoff in Quotr first, I already knew which page to open.

On a new set of plans, my next question would be, “If both diffusers are 200 CFM, why does the one on the right need so much more ductwork?” In Quotr, the Agent is right beside the drawing. I can grab a screenshot of that corner and ask while I’m looking at it.

## What do I need to measure in this room?

I drew a box around the room and asked the Agent, “Trace the outside air, supply air, and return air runs. What should I measure in linear feet? What should I count? What do I need to check against the equipment schedule?”

![Figure 3. Quotr grouped the components by system and flagged what to measure, count, or look up.](../images/posts/quotr-vs-stack-hvac-takeoff-scope-checklist.png)

*Figure 3. Quotr grouped the components by system and flagged what to measure, count, or look up.*

### One damper callout, three dampers

The Agent broke out three supply branches. The upper one feeds a 300 CFM diffuser. The two below it each serve a 200 CFM diffuser. Along with rigid duct and flex duct, the Agent listed volume dampers separately.

There’s just one V.D. callout in the lower right corner. The easy part to miss is the tiny “TYP.” next to it. That told me to check the other branches for the same detail. Sure enough, I counted three dampers.

In STACK, I created a Count called Volume Damper and clicked once on each branch near the diffuser. The list on the left showed 3 EA. If I’d just clicked where I saw the letters V.D., I might have moved on after the first one.

That’s why I like having Quotr read the plan first. Seeing dampers on their own line prompted me to ask, “What about the other two branches?”

## How I had Quotr build the estimate

Once the Agent had identified the three branches, I told it how I wanted to price the work and asked it to create the line items in Estimate.

![Figure 4. The Agent created 32 line items. It split round duct by size, measured in feet and priced by the pound.](../images/posts/quotr-vs-stack-hvac-takeoff-initial-items.png)

*Figure 4. The Agent created 32 line items. It split round duct by size, measured in feet and priced by the pound.*

### My pricing instructions for the Agent

> Break out rigid duct by system, shape, and size. Price it by the pound, flex duct by the foot, and elbows, transitions, and diffusers by the piece. List insulation and hangers separately. For the fan coil unit and outside air fan, include installation labor only. Leave out the cost of the equipment.

![Figure 5. The two diffuser sizes have separate rows. The 1 in each quantity field is a placeholder.](../images/posts/quotr-vs-stack-hvac-takeoff-estimate-lines.png)

*Figure 5. The two diffuser sizes have separate rows. The 1 in each quantity field is a placeholder.*

I made a few edits to the Agent’s 32 line items and ended up with 31. That was a lot quicker than typing in every duct size, airflow, and unit of measure from the plans.

I opened STACK to an empty Takeoffs list and figured I’d start with the three diffusers. Three clicks, right? First I had to decide what to call the two different sizes.

## What it took to count three diffusers in STACK

I clicked New Takeoff, chose Count, and renamed Count 1 to include the diffuser type, airflow (200 CFM), and neck size (8 inches). Then I clicked Start Measuring and marked the two lower diffusers. The upper one was a 300 CFM diffuser with a 9-inch flex connection, so I created a second Count.

| Count settings | Takeoff list |
| --- | --- |
| ![STACK Count settings for a 200 CFM ceiling diffuser with an 8-inch neck.](../images/posts/quotr-vs-stack-hvac-takeoff-count-settings.png) | ![STACK takeoff list showing 7 linear takeoffs and 17 counts.](../images/posts/quotr-vs-stack-hvac-takeoff-takeoffs.png) |

On the left is the setup for the first diffuser. On the right is my takeoff list for the room. I set up 7 linear takeoffs and 17 counts, then drew 15 line segments and marked 22 locations.

The names matter even more with ductwork. Two lines could both say “8-inch duct,” but I price rigid duct by the pound and flex by the foot. I put the system, size, and duct type in each name so I can pick the right one at a glance. Quotr had already filled in those details for me.

## Three sections of duct, one measurement

With my list ready, I calibrated the plan scale and started tracing. Follow the orange lines below. There’s a diagonal run and a horizontal run on the right, plus a short straight piece on the left. All three are 8-inch rigid supply duct. In Quotr, I used one measurement, L6, for all three.

![Figure 6. Orange marks 8-inch rigid supply duct and purple marks flex. All three formulas on the right use L6.](../images/posts/quotr-vs-stack-hvac-takeoff-duct-markup.png)

*Figure 6. Orange marks 8-inch rigid supply duct and purple marks flex. All three formulas on the right use L6.*

### How do I add that short piece on the left?

I linked L6 to the 8-inch supply duct line in my estimate. After tracing the right side, I used the same Mark for the short piece on the left. Quotr added it to L6 and updated all three formulas. I didn’t have to find the line item again or link it a second time.

At the purple section, I switched to flex. It’s also 8 inches in diameter, but I buy it by the foot. Keeping it separate means only the orange runs count toward the sheet metal weight.

I used one Linear takeoff in STACK for all three sections, too. The short piece on the left went right into the same total. The tricky part was the turn on the right.

When I zoomed in, I saw that one end of my diagonal line had snapped to the edge of the duct. I turned off snapping and redrew the runs along the centerline, stopping on either side of the elbow. Since I price elbows by the piece, I switched from Linear to Count, selected the 8-inch elbow, and clicked the bend.

What slows me down is having to stop and set up a new size as I go. In Quotr, when I get to that elbow, its line item is already there.

## One length gives me sheet metal, duct wrap, and hangers

I measure duct in feet and price it by the pound. I’d usually do that conversion in Excel. This time Quotr’s AI Agent had already worked out the factor. The formula for the 8-inch supply duct was L6 × 1.9.

![Figure 7. The red boxes show L6 in the formulas for duct weight, hanger count, and insulation area.](../images/posts/quotr-vs-stack-hvac-takeoff-duct-formulas.png)

*Figure 7. The red boxes show L6 in the formulas for duct weight, hanger count, and insulation area.*

### How much sheet metal is in a foot of duct?

I checked the Agent’s math using the circumference of the 8-inch duct. For every foot of duct, I get π × 8 ÷ 12 ≈ 2.09 square feet of wrap. The 26-gauge metal in this example weighs 0.906 lb per square foot. That gives me π × 8 ÷ 12 × 0.906 ≈ 1.90 lb per linear foot, just as the Agent calculated.

### Same length, different math for hangers

At one hanger every 8 feet, 12.6 ÷ 8 = 1.575. I rounded up to two hangers.

In STACK, I entered a coverage rate for each of three Items in my library. For rigid duct, I set 100 linear feet equal to 190 pounds. For wrap, I used 2.09 square feet per linear foot. For hangers, I used one per 8 feet. Then I attached all three Items to the same Linear takeoff.

![STACK converts 11.83 linear feet to 1.48 hangers, 24.73 square feet of wrap, and 22.48 pounds of sheet metal.](../images/posts/quotr-vs-stack-hvac-takeoff-stack-worksheet.png)

*My STACK worksheet shows 1.48 hangers. I’d need to round that up to place an order.*

## What changed when I added a foot of duct?

I stretched the diagonal run on the right from 5′ 6″ to 6′ 6″ and left the horizontal run at 4′ 5″. I moved one line on the plan and left every unit price alone.

![Figure 8. The red boxes show the length of the diagonal run before and after the change.](../images/posts/quotr-vs-stack-hvac-takeoff-revised-run.png)

*Figure 8. The red boxes show the length of the diagonal run before and after the change.*

Back in Quotr, the sheet metal weight and the area of duct wrap had both changed. So had the material and labor costs on each line.

![Figure 9. Before (top) and after (bottom). Each subtotal at the upper right covers just the duct and wrap.](../images/posts/quotr-vs-stack-hvac-takeoff-cost-change.png)

*Figure 9. Before (top) and after (bottom). Each subtotal at the upper right covers just the duct and wrap.*

| Line item | Before | After | Increase |
| --- | ---: | ---: | ---: |
| 8″ supply duct | 22.14 lb / $393.39 | 24.09 lb / $428.13 | $34.74 |
| Duct wrap | 24.27 ft² / $165.61 | 26.40 ft² / $180.13 | $14.52 |

The two lines went up by $49.26. Did I need another hanger, too? The run was between 8 and 16 feet long both before and after the change, so I still needed two hangers before adding a waste allowance.

In STACK, the same three Items were tied to a single run. My worksheet priced 1.48 hangers, so I’d still have to round up to figure out how many to order. In Quotr, I could read the rounded quantity right off the estimate and see the waste allowance separately.

## What do those two diffusers cost to furnish and install?

Remember those two 200 CFM ceiling diffusers? I marked them on the plan and the quantity in my estimate went to two. At $93.98 each, that’s $187.96 in material. I allowed half an hour per diffuser for installation, so the pair takes one labor hour.

![Figure 10. Quotr’s markup settings (left) and the cost breakdown for both diffusers from the Excel export (right).](../images/posts/quotr-vs-stack-hvac-takeoff-diffuser-cost.png)

*Figure 10. Quotr’s markup settings (left) and the cost breakdown for both diffusers from the Excel export (right).*

### Same diffuser price, different branch costs

I can use the same unit price for both diffusers. The extra duct and elbow on the right have their own line items. If that branch changes, I can update it without repricing the whole diffuser installation.

On other sheet metal jobs, I’ve counted the fittings, converted them to weight, added waste, and priced them by the pound. Here I priced elbows, wyes, and transitions by the piece. You can see that choice right in the estimate.

### What if I get a new labor rate right before the bid is due?

I carried installation labor only for the fan coil unit and outside air fan. Before I send out a bid, I also check my waste factors and labor rates. If a new rate comes in, I can ask Quotr’s Agent to make the change in plain English.

> “Set waste to 10% for rigid supply duct and duct wrap. Change the labor cost for rigid supply duct to $13 per pound. Leave material prices, diffuser counts, and equipment installation costs as they are.”

That’s a sample request. I’d check the 8-inch duct line to make sure the labor cost per pound changed, then confirm I still had two 200 CFM diffusers.

In the STACK Worksheet, I’d look for Waste % and the Unit Cost column under Labor. One row is easy to find. Across several sizes, I have to pick out the rigid supply duct rows from the wrap and hangers listed alongside them. That’s when I appreciate being able to say, “Just the rigid supply duct.”

## I’ve counted the diffusers. Where do the prices come from?

In STACK, the count for my 200 CFM diffusers showed 2 EA. I opened that Count, clicked the plus sign next to Items and Assemblies, and searched the standard library for “diffuser.” I got one hit. It was the diffuser on a fluorescent light fixture.

![My search for “diffuser” in the STACK library turned up a match under Electrical.](../images/posts/quotr-vs-stack-hvac-takeoff-library-search.png)

*My search for “diffuser” in the STACK library turned up a match under Electrical.*

I set up a new library called HVAC Blog Demo. Luckily, I already had the list Quotr’s Agent had put together. I used my edited version of that list to fill in the airflow, connection sizes, conversion factors, and unit prices.

![With a one-to-one coverage rate, two clicks on the plan translate to two diffusers to order.](../images/posts/quotr-vs-stack-hvac-takeoff-item-coverage.png)

*With a one-to-one coverage rate, two clicks on the plan translate to two diffusers to order.*

Once I’d saved the Item, I went back to the Count, searched for the diffuser again, selected it, and clicked Add. Now those two diffusers had a price. At $93.98 in material and $67.93 in labor per diffuser, the pair came to $323.82.

The next time I see that diffuser, I can pull it straight from the library. If the next job calls for a different size, I may have to add it. My projects vary quite a bit, so I like that Quotr starts me off with line items tailored to the plans I’m looking at.

## Which runs make up those 12.6 feet?

Page 2 of the Quotr PDF shows the marked-up plan with the lengths and counts for that sheet right underneath. Follow the orange lines and you can pick out the diagonal and horizontal runs on the right and the short piece on the left.

![Figure 11. Two details from the same PDF page. The legend shows 12.6 LF of rigid duct and 3.8 LF of flex.](../images/posts/quotr-vs-stack-hvac-takeoff-quotr-pdf.png)

*Figure 11. Two details from the same PDF page. The legend shows 12.6 LF of rigid duct and 3.8 LF of flex.*

In STACK, I selected Full Sheet and checked Takeoffs and Annotations. The one-page color PDF showed the diffusers and duct runs without a quantity table. I could also add a Legend before printing to show quantities on the plan.

![STACK PDF detail. Dark blue marks rigid duct, green marks flex, and the teal checks mark the diffusers.](../images/posts/quotr-vs-stack-hvac-takeoff-stack-pdf.png)

*STACK PDF detail. Dark blue marks rigid duct, green marks flex, and the teal checks mark the diffusers.*

To get the quantities, I opened Takeoff Quantity under Reports and downloaded a separate PDF. The 8-inch row showed 11.83 feet. I’d placed the endpoints a little differently on the two takeoffs. To check my work, I opened the STACK plan and report side by side. In Quotr, I had both on one page.

![These rows from the STACK quantity report show lengths. The hanger and wrap calculations are in the estimate.](../images/posts/quotr-vs-stack-hvac-takeoff-quantity-report.png)

*These rows from the STACK quantity report show lengths. The hanger and wrap calculations are in the estimate.*

## Why does $323.82 show up twice in Excel?

If I just need quantities, STACK’s Takeoff Quantity report exports neatly to Excel. I get one row for each of the 24 takeoffs, ready to drop into my own template. To check costs, I exported the estimate as well.

I looked for the two 200 CFM diffusers in the Worksheet tab of the STACK export. There they were on row 3, then again on row 4. Both rows showed a quantity of two and $323.82 in the last column.

Look at where the name falls. On row 3 it’s under Group. On row 4 it’s under Item Name. The group total already includes the item below it. If I summed the entire Subtotal column, I’d charge for four diffusers instead of two.

| STACK row | Group | Item Name | Qty. | Subtotal |
| --- | --- | --- | ---: | ---: |
| 3 | 200 CFM diffuser |  | 2 EA | $323.82 |
| 4 |  | 200 CFM diffuser | 2 EA | $323.82 |

Before I copy the data into my template, I filter out rows with a blank Item Name. That leaves me with 34 detail rows across 24 groups. For 8-inch rigid duct alone, I can see what I’m paying for hangers, wrap, and sheet metal.

### What if the client wants material and labor broken out?

The STACK export gives me the unit cost for each. To get separate totals, I’d multiply the purchase quantity by each unit cost. In the Current View tab of Quotr’s export, I can read both totals on the same row.

| Quotr line item | Qty. | Labor hrs. | Material | Labor | Total |
| --- | ---: | ---: | ---: | ---: | ---: |
| 200 CFM diffuser | 2 EA | 1.00 | $187.96 | $135.86 | $323.82 |

The unit prices match, and both estimates come to $323.82 for the pair. When a client asks for the breakdown, I reach for the Quotr export. It saves me a round of filtering and two columns of formulas.

## Why I’d start my next HVAC takeoff in Quotr

Doing the takeoff in Quotr first gave me a head start in STACK. I knew to turn to page 15, and when it came time to build the library, I already had a list broken out by airflow, duct size, and pricing unit.

Give me a fresh set of plans and I’d still open Quotr first. If I spot a tiny note like V.D. (TYP.), I can send a screenshot to the Agent right next to the drawing and check the other branches while I’m there. That beats remembering the dampers halfway through the takeoff and having to double back.

What sold me, though, was that extra foot. I changed one line on the plan. The duct went up $34.74 and the wrap went up $14.52. How many times did I have to reenter that length? Not once.

## References

- [Create Custom Items](https://support.stackct.com/hc/en-us/articles/47345418272019-Create-Edit-or-Delete-Custom-Items)
- [Create Takeoffs and Item Formulas](https://support.stackct.com/hc/en-us/articles/47342466736787-Create-Takeoffs-TE)
- [Estimate Worksheet Data Explained](https://support.stackct.com/hc/en-us/articles/47345800517139-Estimate-Worksheet-Data-Explained)
- [Takeoff Toolbar and Print](https://support.stackct.com/hc/en-us/articles/49877216095123-Takeoff-Toolbar-TE)
