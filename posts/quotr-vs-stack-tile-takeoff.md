---
title: "Quotr vs. STACK for Tile Takeoff: How I Find, Measure, and Price Tile Across Multiple Drawings"
description: "Follow the same tile takeoff in Quotr and STACK, from finding finish codes across drawings to measuring openings and checking labor and material costs."
slug: quotr-vs-stack-tile-takeoff
pubDate: 2026-12-22
authors:
  - jia-long
tags:
  - takeoff
  - estimating
  - software-comparison
  - flooring
draft: true
category:
  - software
showOn:
  - industry-insights
bannerImage: ../images/posts/quotr-vs-stack-tile-takeoff-quotr-floor-estimate-link.png
bannerImageAlt: "Tile takeoff outline in Quotr on a restroom floor finish plan"
postBannerImage: ../images/posts/quotr-vs-stack-tile-takeoff-quotr-floor-estimate-link.png
postBannerImageAlt: "Measured FL-04 restroom floor tile on the finish plan in Quotr"
---
Authors: [Jia Long](../authors/jia-long.md)

When I start a tile takeoff, I usually go straight to the finish schedule. It gives me the finish code, the tile size and a general idea of where the tile goes. The FL-04 tag in the first-floor restroom next to the library might also turn up on the third floor. If I miss a room, my estimate comes up short no matter how carefully I measure the others.

When the same tile shows up in several rooms across multiple floors, how do I make sure I haven’t missed a location? And how do I check that the quantities I took off the plans and elevations made it into the estimate correctly?

I priced five items for one restroom and one fireplace using the same Rev 3 drawings for a senior living project. My total was \$2,748.62 in Quotr and \$2,798.18 in STACK, a difference of \$49.56 (1.8%).

With the drawings uploaded, I’d budget 16–27 minutes in Quotr and 27–43 minutes in STACK for this scope.

## 1. How I found all six locations for FL-04

I asked Quotr’s built-in AI Agent to group the FL-04 locations by floor. In STACK, I searched for FL-04 and opened each sheet in the results.

| ![The AI Agent in Quotr lists FL-04 locations by floor.](../images/posts/quotr-vs-stack-tile-takeoff-quotr-finish-search.png) | ![STACK shows five hits on ID-1.30 and one each on ID-1.32 and ID-7.01.](../images/posts/quotr-vs-stack-tile-takeoff-stack-finish-search.png) |
| --- | --- |

Figure 1. Quotr lists locations by floor (left). STACK shows matches on three sheets (right), including the finish schedule.

| **Sheet** | **Hits** | **What I found**                                                  |
|-----------|----------|-------------------------------------------------------------------|
| ID-1.30   | 5        | Level 1. One by the library, four near the offices and copy area. |
| ID-1.32   | 1        | Level 3. One off the corridor. The room use is unclear.           |
| ID-7.01   | 1        | Finish schedule entry only.                                       |

I ruled out the finish schedule on ID-7.01 and confirmed six locations on the plans, five on ID-1.30 and one on ID-1.32.

## 2. Which of the six locations did I price?

I kept all six locations on my list. Only one was in scope for floor tile, the first-floor restroom next to the library. The tile base and wall tile in that restroom and the two tile finishes on the library fireplace brought the total to five items.

| **Tag** | **Scope**                                                | **Sheet reference**   | **Unit** |
|---------|----------------------------------------------------------|-----------------------|----------|
| FL-04   | Restroom floor tile                                      | ID-1.30               | SF       |
| WB-03   | Tile base, excluding the door opening                    | ID-1.40 and ID-1.30   | LF       |
| TL-06   | Upper tile band on the wet wall                          | ID-1.40 and 6/ID-2.10 | SF       |
| TL-04   | Arched mosaic fireplace surround                         | 5/ID-2.10             | SF       |
| TL-01   | Inner surround and plinth, excluding the firebox opening | 5/ID-2.10             | SF       |

On ID-1.30, I traced FL-04 along the inside face of the restroom walls. The adjoining area to the right is tagged FL-03, so I left it out. On ID-1.40, all the restroom walls call for WB-03 tile base, but only the wet wall gets TL-06. To check the height of the tile, I turned to Elevation 6 on ID-2.10.

| ![FL-04 inside the restroom and FL-03 to the right.](../images/posts/quotr-vs-stack-tile-takeoff-floor-finish-plan.png) | ![Wall finish callouts for the wet wall and other walls.](../images/posts/quotr-vs-stack-tile-takeoff-wall-finish-plan.png) | ![Restroom north elevation with TL-06 above WD-03.](../images/posts/quotr-vs-stack-tile-takeoff-restroom-elevation.png) |
| --- | --- | --- |

Figure 2. From left to right, the FL-04 and FL-03 floor finishes on ID-1.30, the wall finishes on ID-1.40 and Elevation 6 on ID-2.10.

### Checking the scale on each sheet

Every time I switch sheets, I check the scale before I accept a measurement. I used ⅛″ = 1′-0″ for the floor plan and ¼″ = 1′-0″ for the elevations. At those scales, an inch on the plan represents 8 feet in the field. On the elevation, that same inch represents 4 feet.

## 3. How I started the takeoff in Quotr and STACK

In Quotr, I asked the AI Agent to draw all five measurements in one request. Quotr showed 20 seconds for drawing alone, excluding the search and approvals. After I approved the AI Agent’s request to save the measurements, I checked each one against the drawings and adjusted one section of the wall line.

![Quotr asks to save five drawings as measurements.](../images/posts/quotr-vs-stack-tile-takeoff-quotr-save-measurements.png)

Quotr prompted me to save five measurements, starting with FL-04 in the restroom next to the library.

In STACK, I set up four Area takeoffs and one Linear takeoff. Once I’d traced each finish, I attached the appropriate item from the cost library.

## 4. Where do the floor tile and tile base stop at the doorway?

In Quotr, I straightened the jog by the sink so the base followed the north wall. I checked that the base stopped at both door jambs, leaving the opening clear. My final takeoff was 57.35 SF of floor tile and 27.06 LF of base.

In STACK, I used Detect → Rooms to find the restroom. By the time I checked about 43 seconds later, the room outline and full perimeter were visible. I traced the floor tile and base separately because they stop at different points.

With Area, I closed the floor outline across the threshold for a total of 58.55 SF. For WB-03, I used Linear to trace the walls from jamb to jamb, skipping the door opening.

| ![Restroom outline before the north wall adjustment.](../images/posts/quotr-vs-stack-tile-takeoff-quotr-floor-initial.png)         | ![Updated Quotr floor and base, 57.35 SF and 27.06 LF.](../images/posts/quotr-vs-stack-tile-takeoff-quotr-floor-base-reviewed.png) |
| --- | --- |
| ![STACK base line breaks at the door and reads 27 feet 10 inches.](../images/posts/quotr-vs-stack-tile-takeoff-stack-base-doorway.png) |                                                                                                                                                                   |

Figure 3. The top row shows my Quotr takeoff before and after the adjustment. I priced the version on the right. Below, the WB-03 line in STACK stops at the doorway on the left. STACK displays 27′10″ to the nearest inch. The export shows 27.86304 LF, rounded to 27.86 LF in the table.

### What would the full room perimeter add to the cost of tile base?

The displayed lengths differ by 2.65 LF (30.51 − 27.86). The two measurements follow slightly different paths, so I can’t use that difference as the clear width of the doorway.

| **Item**                | **Using displayed quantities** | **Added cost**    |
|-------------------------|--------------------------------|-------------------|
| Material with 10% waste | 2.65 × 1.10 × \$5.08           | \$14.81           |
| Installation labor      | 2.65 × \$10.80                 | \$28.62           |
| **Total**               | **Before markup**              | **About \$43.43** |

Using the full perimeter would have added about \$43 in direct costs for this restroom alone. I excluded the door opening in both estimates.

## 5. How high does the wall tile run?

ID-1.40 shows WB-03 on every wall. Using the full base run to calculate wall tile would pick up walls that don’t get TL-06. I measured straight along the face of the wet wall, then followed the TL-06 leader on Elevation 6 on ID-2.10. The tile runs from the top of WD-03 to the ceiling.

In Quotr, I checked that the pink area the AI Agent drew ran from the top of WD-03 to the ceiling. I assumed the tile continued behind the mirror and kept the full 26.15 SF.

In STACK, I selected New Measurement → Area on Elevation 6 of ID-2.10. From the upper left corner, I traced the ceiling line and both sides of the band, then closed the outline along the joint between TL-06 and WD-03. With the same allowance for tile behind the mirror, I measured 26.35 SF.

| ![Quotr highlights 26.15 SF of tile above the wainscot.](../images/posts/quotr-vs-stack-tile-takeoff-quotr-wall-tile.png) | ![STACK outline follows the upper tile band.](../images/posts/quotr-vs-stack-tile-takeoff-stack-wall-tile.png) |
| --- | --- |

Figure 4. The TL-06 takeoff in Quotr (left) measured 26.15 SF. My manual takeoff in STACK (right) came to 26.35 SF.

### How much of the mirror overlaps the tile?

Before bidding, I’d check the mounting detail and the specs. If the mirror goes over the tile, I’d keep the full band. If the specs call for omitting tile behind the mirror, I’d deduct only the portion within TL-06. The bottom of the mirror extends into WD-03, so deducting the entire mirror would leave me short.

The net areas differed by 0.20 SF. With 10% waste, the exports showed purchase quantities of 28.77 SF in Quotr and about 28.98 SF in STACK. Until I confirm the detail, I’d note in the estimate that I included tile behind the mirror.

## 6. Taking off the fireplace arch and deducting the opening

On the north elevation of the library, I followed the finish leaders to separate the arched mosaic surround (TL-04) from the inner surround and plinth (TL-01). Then I checked the takeoff at the firebox opening.

| ![Library elevation showing the two fireplace finishes.](../images/posts/quotr-vs-stack-tile-takeoff-fireplace-elevation.png) |
| --- |

Figure 5. Elevation 5 on ID-2.10. The leaders distinguish the inner surround, plinth and outer arch. ST-01 points to the stone mantel.

| ![Quotr inner surround and plinth with an open firebox.](../images/posts/quotr-vs-stack-tile-takeoff-quotr-fireplace-net.png) | ![STACK rectangular cutout inside the fireplace surround.](../images/posts/quotr-vs-stack-tile-takeoff-stack-fireplace-cutout.png) |
| --- | --- |

Figure 6. The inner surround and plinth measure 10.20 SF in Quotr (blue, left) and 10.15 SF in STACK (light green, right). Both exclude the firebox.

### Where I check for gaps and overlaps

Quotr’s AI Agent had already excluded the firebox opening. I checked that the blue outline included both ends of the plinth. The inner surround and plinth came to 10.20 SF, and the outer mosaic measured 8.35 SF.

In STACK, I used New Measurement → Area to trace TL-04 and TL-01 separately. I then used a rectangular Cutout to remove the firebox opening from TL-01. That left 10.15 SF for the inner surround and plinth and 8.48 SF for the outer mosaic.

I zoom in where the arch meets each vertical edge to check for gaps or overlaps between the two finishes. Then I follow the plinth across the bottom to make sure both ends are included. In both estimates, I used the net area directly. A second deduction for the opening would leave me short.

## 7. From five measurements to five priced items

After I approved the five measurements in Quotr, I checked the outlines against the drawings. The AI Agent then created five line items and linked the quantities. I checked the material, unit and measurement ID on each line.

| ![Quotr approval details for measurements L3 and S5.](../images/posts/quotr-vs-stack-tile-takeoff-quotr-review-details.png) | ![Selected FL-04 measurement on the restroom plan.](../images/posts/quotr-vs-stack-tile-takeoff-quotr-floor-estimate-link.png) |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|

Figure 7. In the AI Agent’s approval details (left), L3 excludes the doorway and S5 notes the mirror assumption. Selecting FL-04 in the estimate brings up the corresponding floor area (right).

I checked the two items affected by the north wall adjustment first. S4 showed 57.35 SF of FL-04 floor tile and L3 showed 27.06 LF of WB-03 base. I traced S5 to the wet wall, S6 to the outer mosaic and S7 to the inner surround and plinth.

I gave the AI Agent the project ZIP code and asked it to look up suggested local material prices and labor rates and fill them in on the estimate.

![Quotr estimate showing five measurement IDs, net quantities, units, material costs, labor costs and a direct cost of $2,112.43.](../images/posts/quotr-vs-stack-tile-takeoff-quotr-estimate.png)

Figure 8. Quotr shows the linked measurement ID, quantity, unit, material cost and labor cost for each tile item. The five items total \$2,112.43 in direct costs.

In STACK, I attached a library item to each takeoff. The quantities carried over to the worksheet, where I checked the specs, unit costs and waste factors. For TL-06, I used a 4″ × 4″ library item as a placeholder for the 5″ × 5″ tile on the drawings. I also used a 4″-high wall base item in STACK as a placeholder for WB-03. The finish schedule on ID-7.10 specifies a 3″ × 12″ porcelain bullnose base. In both estimates, I used \$5.08/LF for material and an effective labor rate of \$10.80 per installed LF. Before bidding, I’d verify pricing in both estimates against the specified tile and installation details.

## 8. If I order 10% extra tile, does labor go up too?

I entered Quotr’s material prices in STACK and matched the labor cost per installed SF or LF. I used the same waste percentages in both estimates and kept each takeoff’s net quantities.

| **Finish**   | **Unit** | **Waste** | **Quotr net** | **STACK net** | **Quotr cost** | **STACK cost** |
|--------------|----------|-----------|---------------|---------------|----------------|----------------|
| FL-04 Floor  | SF       | 10%       | 57.35         | 58.55         | \$953.82       | \$973.80       |
| WB-03 Base   | LF       | 10%       | 27.06         | 27.86         | \$443.35       | \$456.62       |
| TL-06 Wall   | SF       | 10%       | 26.15         | 26.35         | \$315.17       | \$317.42       |
| TL-04 Mosaic | SF       | 15%       | 8.35          | 8.48          | \$226.12       | \$229.60       |
| TL-01 Inner  | SF       | 15%       | 10.20         | 10.15         | \$173.97       | \$173.15       |

Both estimates cover the same five items. Areas are in square feet (SF) and lengths in linear feet (LF).

![STACK worksheet showing net quantities, waste and unit costs.](../images/posts/quotr-vs-stack-tile-takeoff-stack-estimate.png)

Figure 9. In STACK, the FL-04 group total and the item directly below it both show \$973.80. I counted that cost once.

### Why are there two labor rates for the same floor tile?

Suppose I install 100 SF and order 110 SF to allow for cuts and breakage. At \$7.26 per installed SF, I budget \$726 for labor. To get the same \$726 on a worksheet that uses all 110 SF, I enter \$6.60 per purchased SF. If I change the waste allowance, I need to recalculate that rate.

That’s why Figure 9 shows two labor rates for FL-04. With 10% waste, the item row shows \$6.60/SF for 64.40 SF purchased, and the group row shows \$7.26/SF for 58.55 SF installed. Using the unrounded quantities from the STACK export, both give \$425.07 in labor.

I divided the labor cost for each of the other four items by its net installed quantity. All four rates matched my targets to the nearest cent.

### FL-04 installed area and purchase quantity

| **FL-04**                    | **Quotr**    | **STACK**    |
|------------------------------|--------------|--------------|
| Installed area               | 57.35 SF     | 58.55 SF     |
| Purchase quantity with waste | 63.09 SF     | 64.40 SF     |
| Material                     | \$537.53     | \$548.73     |
| Labor                        | \$416.29     | \$425.07     |
| **Direct cost**              | **\$953.82** | **\$973.80** |

I used \$8.52/SF for material in both estimates. The difference came to \$11.20 for material and \$8.78 for labor. I rounded quantities to two decimal places and took the dollar amounts directly from the exports.

## 9. Why were the estimates \$49.56 apart with the same four rates?

The Quotr test project already included all four charges. I verified the rates and cost bases, then set up matching entries under Other Costs in STACK. For this comparison, I applied 15% for overhead and profit, 5% for contingency and 5% for insurance separately to direct costs. I applied the 10% material tax to materials alone.

| **Cost**            | **Basis**                 | **Quotr**      | **STACK**      |
|---------------------|---------------------------|----------------|----------------|
| Material            | —                         | \$1,080.79     | \$1,099.46     |
| Labor               | —                         | \$1,031.64     | \$1,051.13     |
| Direct cost         | Material + labor          | \$2,112.43     | \$2,150.59     |
| Overhead and profit | 15% of direct cost        | \$316.87       | \$322.59       |
| Contingency         | 5% of direct cost         | \$105.62       | \$107.53       |
| Insurance           | 5% of direct cost         | \$105.62       | \$107.53       |
| Material tax        | 10% of material           | \$108.08       | \$109.95       |
| **Total**           | **Direct cost + charges** | **\$2,748.62** | **\$2,798.18** |

![STACK Other Costs with separate direct cost and material bases.](../images/posts/quotr-vs-stack-tile-takeoff-stack-other-costs.png)

Figure 10. STACK’s Basis Amount column shows \$2,150.59 for the three charges on direct cost and \$1,099.46 for material tax.

In STACK, I named the line “Insurance Tax” and applied the same 5% insurance allowance as in Quotr. The four STACK charges total \$647.59 before rounding each line to cents. Adding the displayed amounts gives a penny more.

STACK came in 1.80% higher. Of the \$49.56 difference, \$38.16 came from direct costs and \$11.40 from the four additional charges.

### Where I’d check the takeoff first

| **Finish**                      | **Net qty. (STACK − Quotr)** | **Direct cost difference** |
|---------------------------------|------------------------------|----------------------------|
| FL-04 Floor tile                | +1.20 SF                     | +\$19.98                   |
| WB-03 Tile base                 | +0.80 LF                     | +\$13.27                   |
| TL-06 Wall tile                 | +0.20 SF                     | +\$2.25                    |
| TL-04 Outer mosaic              | +0.13 SF                     | +\$3.48                    |
| TL-01 Inner surround and plinth | −0.05 SF                     | −\$0.82                    |

Floor tile and base accounted for \$33.25 of the direct cost difference. I’d go back to the threshold and check where the base stops at each jamb. The fireplace arch took more care to trace, but the inner surround and plinth differed by just \$0.82 in direct costs.

With the same test rates in both estimates, I still need the drawings to judge which outline is more accurate.

## 10. How much time would I allow from plan review to export?

With eight sheets uploaded, I’d budget 16–27 minutes in Quotr and 27–43 minutes in STACK for one estimator, including processing time. In STACK, I used existing library items and allowed time to enter Quotr’s reference prices. I didn’t need a separate price search.

### Estimated time by task (minutes)

| **Task**                                     | **Quotr** | **STACK** |
|----------------------------------------------|-----------|-----------|
| Find locations and check scales              | 4–6       | 5–8       |
| Measure or review three restroom finishes    | 3–5       | 6–9       |
| Trace or check both surrounds and the cutout | 2–4       | 4–7       |
| Set up or review five estimate line items    | 3–5       | 5–8       |
| Look up or enter rates and check pricing     | 2–3       | 3–5       |
| Check charges and export the estimate        | 2–4       | 4–6       |
| **Total minutes**                            | **16–27** | **27–43** |

I leave time to try a second search term. In STACK, FIREPLACE didn’t bring up the elevation I needed. LIBRARY took me to the right room.

In STACK, I’d allow 2–3 minutes per restroom finish to set up the takeoff, read the detail and trace it once. In Quotr, I’d check the wall line, the door opening and the height of the tile on the wet wall.

In Quotr, I’d allow 3–5 minutes to review the five line items and their links, plus 2–3 minutes for the ZIP code lookup and a quick check of the rates.

In STACK, I’d allow 1 to 1½ minutes per item to find and attach it, plus 3–5 minutes across all five to enter prices, set waste factors and check the labor rate conversions.

With an established company library in STACK, I could reuse current prices, labor rates and waste factors and focus my pricing checks on missing items, outdated rates and specialty finishes. A template with the charges already set up could also save time. In Quotr, I’d allow more time if the outlines needed extensive corrections.

## 11. Tile takeoff in Quotr and STACK, side by side

| **Task**         | **Quotr**                                                              | **STACK**                                                                                 |
|------------------|------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| Find FL-04       | Ask the AI Agent for locations by floor and sheet.                     | Search for the tag and open the three matching sheets.                                    |
| Check the scope  | Verify each location on the plans.                                     | Exclude the schedule hit and count six locations.                                         |
| Set up takeoffs  | Request all five measurements together.                                | Create four area takeoffs and one linear takeoff.                                         |
| FL-04 floor      | Check the outline at the threshold.                                    | Locate the room with Detect and trace it with Area.                                       |
| WB-03 base       | Adjust the north wall line and check both jambs.                       | Trace with Linear, stopping at the door.                                                  |
| TL-06 wall       | Check the edges of S5 and the mirror assumption.                       | Trace the upper band on the north elevation.                                              |
| TL-04 mosaic     | Check the curve the AI Agent traced.                                   | Trace the outer mosaic along the arch.                                                    |
| TL-01 inner tile | Verify the firebox opening and plinth.                                 | Trace the inner tile and use Cutout for the opening.                                      |
| Price the work   | Review linked quantities. Have the AI Agent look up and enter rates by ZIP code. | Attach library items to bring in quantities. Enter Quotr’s reference rates, set waste and adjust labor rates. |
| Add charges      | Verify existing rates and cost bases.                                  | Add four rows and select a cost basis for each.                                           |
| Check the export | Trace line items back to their IDs and check costs.                    | Check item quantities and avoid counting group totals twice.                              |

In STACK, I traced all five finishes myself. In Quotr, I started with five outlines to review. That gave me more time to check details that could change my price. I caught the jog by the sink and still had to decide whether to include tile behind the mirror. Before bidding, I’d check the mounting detail. If it’s unclear, I’d state in my bid that I included tile behind the mirror.

I found FL-04 in six locations and priced just one. Before I submit the bid, I want to be able to point to the restroom next to the library on ID-1.30 and explain why the other five locations were outside my scope.
