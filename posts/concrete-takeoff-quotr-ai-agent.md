---
title: Concrete Takeoff with Quotr AI Agent From Plan Markup to Estimate
description: Follow a footing takeoff from bid drawings to a priced estimate, then trace quantities back to the plan with Quotr's AI Agent.
slug: concrete-takeoff-quotr-ai-agent
pubDate: 2026-12-04
authors:
  - quotr-ai
tags:
  - concrete
  - takeoff
  - estimating
  - ai-estimating
  - how-to
draft: false
category:
  - software
showOn:
  - industry-insights
bannerImage: ../images/posts/concrete-takeoff-quotr-scope-summary.png
bannerImageAlt: Quotr AI Agent concrete scope summary and Estimate line items
postBannerImage: ../images/posts/concrete-takeoff-quotr-scope-summary.png
postBannerImageAlt: Quotr AI Agent concrete scope summary and Estimate line items
---
Authors: [Quotr.ai](../authors/quotr-ai.md)

How do I trace a concrete estimate back to the plan? I used to mark each footing by hand and then enter the quantities into my estimate. Now I confirm the scope in Quotr, ask the AI Agent to mark the footings directly on the drawing, and link the quantities to the line items I’ve already set up. Once I have a preliminary cost, I can go back to the markup and see what went into it.

There’s less marking by hand and less reentering quantities. Based on my initial use, I estimate roughly a 50% improvement in markup productivity. Here’s how I use the Agent on a footing takeoff and what I still check myself.

## 01 Review the bid drawings before building the estimate

Ask the Agent to list the scope and cite the drawings. Upload the bid set and describe your scope. Have the Agent check the structural plans, footing schedule, sections, and general notes for isolated footings, strip footings, grade beams, slabs, and formwork. Ask for the sheet or detail for each item. Include rebar, excavation, and backfill only if in scope. [1][2]

Confirm the scope, then create the line items. Check what’s new and what’s existing to remain, along with the name and unit of measure for each item. Then ask the Agent to create those line items in Quotr’s Estimate. Add quantities once the line items are in place.

## 02 Check the Estimate for missing items

Compare the line items with the scope you confirmed. If your scope includes footing side forms but your estimate only has a concrete placement item, tell the Agent: “Add an isolated footing side-form item in SF and keep the existing concrete placement item.” The Agent will use your existing groups. Check the group and unit, and make sure the new item doesn’t duplicate anything.

![Quotr AI Agent scope summary alongside the Concrete group in the Estimate](../images/posts/concrete-takeoff-quotr-scope-summary.png)

*Figure 1. The Agent’s scope summary alongside the Concrete group in the Estimate.*

## 03 Mark the plan, link the quantities, and price the item

Start with a line item you’ve already set up. Figure 2 shows continuous footing underpinning. The Agent marks the runs on the foundation plan, measures the total length, and links it to the Estimate line item. To get cubic yards, multiply the length in feet by the footing’s cross-sectional area in square feet and divide by 27. A set unit price then gives you a preliminary cost. [3]

> **Example prompt:** “On [sheet number], mark the runs that call for continuous footing underpinning. Measure the total length, link it to [Estimate line item], and calculate cubic yards using the footing dimensions on the plans. Flag any drawing conflicts by location.”

![Quotr AI Agent underpinning markup linked to an Estimate line item](../images/posts/concrete-takeoff-underpinning-markup.png)

*Figure 2. Red markup shows the underpinning runs on the foundation plan. The linked Estimate formula converts measured length to concrete volume.*

### Isolated footings: concrete volume and formwork area

Measure concrete by volume. For identical rectangular footings, multiply the count by length × width × thickness. With dimensions in feet, divide the result by 27 to convert cubic feet to cubic yards (CY). Check steps, thickened sections, and pedestals against the details so you don’t count overlapping volumes twice.

Measure side forms by the area actually formed. Use the same footing markup to calculate a separate formwork line item. If all four sides are formed to the same height, use count × 2 × (length + width) × actual form height. Enter dimensions in feet to get square feet (SF). Count only the faces that require forms. If the drawings don’t make that clear, document your assumption or submit a request for information (RFI).

## 04 Go back to the plan to verify the preliminary cost

Check the markup location, then check the quantity. Open the source sheet from the Estimate. Check that the right footings are marked, look for missed or duplicate counts, and verify measurement boundaries. Check the scale, units, footing schedule, formula, and linked line item.

Recheck the quantities and costs after a correction. In Figures 3a and 3b, one of the marked underpinning runs extends farther after review. After correcting the markup, verify that the linked length and concrete volume reflect the change, then recheck the cost. Also confirm what the unit price covers, such as whether pumping is included in placement or stripping is included in formwork.

![Initial underpinning markup and linked Estimate line item before correction](../images/posts/concrete-takeoff-before-correction.png)

*Figure 3a. Before correction: the initial underpinning markup and its linked Estimate line item.*

![Corrected underpinning markup and linked Estimate line item](../images/posts/concrete-takeoff-after-correction.png)

*Figure 3b. After correction: the longer run is reflected in the markup for the same Estimate line item.*

## 05 Repeat until the estimate is complete

Review each item before moving on. Repeat the same sequence for footings, beams, slabs, and formwork: name the line item, mark and link the takeoff, then verify and correct it. Before submitting, check for missing quantities, missing prices, and open questions. Export the Full Cost Breakdown and marked-up PDF, and spell out the scope, exclusions, and allowances in the proposal.

## Frequently asked questions

### Can the Agent mark up and link several items at once?

Yes. List the items and the sheets or areas for each. Then check each markup and link so quantities for different sizes or areas stay separate.

### How specific does my prompt need to be?

There’s no fixed format. Try: “Mark [Estimate line item] on the plan and link the quantity.” If items or areas are easy to mix up, add the sheet, gridlines, or footing type.

### Do I have to move new items into my existing groups?

Usually no. The Agent uses your existing groups when it creates new line items. If group names are similar, specify the one you want.

### What should I always check after I see a preliminary cost?

Check what’s marked and measured on the drawing and which line item it feeds. If a markup changes, recheck every affected line item.

Try it with a footing plan you already know. Ask the Agent to create one isolated footing concrete line item, mark up the plan, and link the result. Then go from the Estimate back to the drawing. You’ll see which steps it saves you and where your judgment still matters.

## References

1. Quotr Concrete: Takeoff and estimating for footings, slabs, and formwork
2. Quotr Prompt Library: Prompts for concrete scope and drawing references
3. Quotr Product Blog: Linking takeoff measurements to Estimate line items
