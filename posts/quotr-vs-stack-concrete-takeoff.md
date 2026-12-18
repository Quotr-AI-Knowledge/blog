---
title: "Quotr vs. STACK for Concrete Takeoff: How I Build and Check a Foundation Estimate"
description: "I use Quotr and STACK to price a foundation plan. See why I deduct 20 SF of formwork without cutting concrete, and how a shorter curb changes both costs."
slug: quotr-vs-stack-concrete-takeoff
pubDate: 2026-12-17
authors:
  - shunjiang-liu
tags:
  - concrete
  - takeoff
  - estimating
  - ai-estimating
  - software-comparison
draft: true
category:
  - software
showOn:
  - industry-insights
bannerImage: ../images/posts/stack-vs-quotr.ai.jpg
bannerImageAlt: STACK vs. Quotr.ai
postBannerImage: ../images/posts/stack-vs-quotr.ai.jpg
postBannerImageAlt: STACK vs. Quotr.ai
---
Authors: [Shunjiang Liu](../authors/shunjiang-liu.md)

I’m a concrete estimator at Quotr. On this job, I had to price the new footings separately from the underpinning of existing footings and check the concrete, rebar, and formwork quantities. On foundation plan S-2, a new strip footing ran right alongside the underpinning. Before I could add up any lengths, I had to decide which runs shared a cross section.

I was still building my company’s cost library when I first used Quotr and STACK on this project. I wanted to see which tool would make it easier to put together the item list. At bid review, I needed to trace each measurement to the items that used it. If the concrete and formwork shared a length, would a change to one affect the other?

## 1. Getting started without a company cost library

In STACK, I can start with a prebuilt concrete assembly. If my company prices the work differently, I copy the assembly into my library and adjust the materials, labor, quantity formulas, and unit prices. When I was learning STACK, working through those settings often took longer than tracing the footing.

In Quotr, I asked the AI Agent to read the drawings and build an item list. It can match items to an existing company library and fill gaps from Quotr’s built-in catalog, organized by CSI MasterFormat.

> **Example prompt**
>
> Review S-1 and S-2. Separate new footings from underpinning. Match items from our library where available. Flag any items that use the built-in catalog for my review.

I checked the footing types, sheet references, and units on that first pass. Four kinds of work on this plan needed separate line items.

| Estimate item | What I check |
| --- | --- |
| Isolated footings, Marks A, B, and C | Count each type separately (EA). Use the dimensions for each mark to calculate concrete volume. |
| Mark D strip footing, 16″ × 18″ | Add up the runs with this cross section in linear feet (LF), then convert the length to cubic yards (CY) of concrete. |
| New continuous footing, 12″ × 16″ | Measure this run separately from Mark D and apply its own cross section. |
| Underpinning of existing footings | Measure only the designated runs. Confirm the net cross section of the new concrete before pricing. |

![Quotr cites sheets S-1 and S-2 beside a draft list of concrete items.](../images/posts/quotr-concrete-item-list.png)

*Figure 1. The Agent cites S-1 and S-2 on the left. On the right, a “1” in a row without a linked measurement is a placeholder.*

## 2. From a line on the plan to a priced item

Once I’ve separated the new work from the underpinning, I want to be able to trace each quantity back to the plan. In STACK, I usually mark the endpoints myself. In Quotr, I can tell the Agent which runs to measure and which row to link them to, then check the lines it draws.

I check the scale first. S-2 shows 1/4″ = 1′-0″, or 1:48 on the original sheet. The PDF may have been resized. Foundation Note 9 directs me to the architectural drawings for dimensions. I calibrate against a known dimension and check a second one before taking off the rest of the sheet.

### How I measured Mark D and checked the assembly in STACK

I selected **Volume 3D**, entered a width of 16″ and a depth of 18″, and marked the endpoints. Tracing the run myself lets me check its limits as I go. I can skip a separate pass to catch runs an AI tool might have missed or added.

![The green line in STACK traces the Mark D strip footing. The Volume 3D takeoff appears on the left.](../images/posts/stack-mark-d-footing.png)

*Figure 2a. The takeoff with the 3D icon records the concrete volume for the run marked in green.*

I linked the assembly to the takeoff and opened the **Estimate Worksheet** to check concrete, rebar, pumping, and formwork. I always read the units before I compare the numbers.

![The expanded STACK footing assembly shows measured quantities, pricing units, and line costs.](../images/posts/stack-footing-worksheet.png)

*Figure 2b. The worksheet shows 0.57 m³ of concrete and a corresponding pricing quantity of 0.74 CY.*

One detail gave me pause. Rebar appeared both as a separate item and inside the footing assembly. The standalone row showed zero cost, so I couldn’t conclude that the bid included rebar twice. Before entering a rate, I’d check which row already carried that cost.

Once I’ve set up an assembly, I can reuse it on similar jobs. If a quantity looks off, I check the measurement first, then review the editable conversion factors, assembly inputs, and formulas in the worksheet.

For a footing I haven’t priced before, I prefer to see exactly which runs I’m taking off before I settle on a formula. That’s where I found Quotr helpful.

### How I marked and linked the underpinning in Quotr

I selected the underpinning row and asked the Agent to mark the runs on S-2, add their lengths, and link the total to that row. In Figure 2c, you can see that I entered “18″ depth” in the request. That was my working assumption for the first calculation.

![Two red underpinning runs on S-2 feed measurement L1 into the selected line item in Quotr.](../images/posts/quotr-underpinning-link.png)

*Figure 2c. L1 combines the two red runs. Figures 2a and 2c illustrate different tasks, so their quantities can’t be compared directly.*

I checked the endpoints of the red lines, then looked at the **1.5** in the formula. The Agent used a section 12″ wide and 18″ deep, or 1.5 square feet (SF). The math checked out at **7.39 LF × 1.5 SF ÷ 27 ≈ 0.41 CY**. I still needed to verify both dimensions.

The underpinning callout at Grid C says 18″ wide by 16″ deep. The nearby “18″ TOTAL” refers to the total thickness of the widened stem wall. Before pricing the underpinning, I’d ask the designer what the 24″ dimension in Detail 6 spans and confirm how much of the section the existing footing occupies. I’d use the net area of the added concrete to calculate the volume for the bid.

> **How I’d ask after reviewing the plan**
>
> Mark only the underpinning runs on S-2. Link their combined length to this item. Show the LF-to-CY formula and flag any dimensions that need confirmation.

## 3. Following the 4″ dimension in Detail 5

The 4″ dimension in Detail 5 raised the same issue as the 18″ note at the underpinning. What exactly did it measure? The same 4″ dimension appears in several places on that sheet. When I search the plan text with STACK Assist, I have to compare detail numbers and follow the dimension lines to find the one I need.

In Quotr, I sent the Agent a screenshot that included Detail 5, the dimension lines, and the surrounding notes. I could point to the exact callout without sorting through search results or retyping the notes.

> **Example prompt**
>
> In Detail 5, what does the 4″ dimension refer to? Identify the footing width, depth and formed faces. Flag anything the detail does not show.

![The Quotr Agent identifies the 4-inch slabs on grade on both sides of the footing in Detail 5.](../images/posts/quotr-detail-5.png)

*Figure 3. An excerpt from the Agent’s explanation of Detail 5.*

The Agent identified 4″ as the thickness of the slabs on grade on either side of the footing. The detail is marked **N.T.S. (not to scale)**, so I can’t measure the image on screen to fill in missing dimensions. I still need the footing schedule and applicable sections to verify the footing width, depth, and height of the side forms.

## 4. Why I’d deduct 20 SF of formwork and keep all 8.89 CY of concrete

Once I know the dimensions, I still have to decide which faces need forms. That decision changes what the contractor pays for.

**Illustrative example.** Take a strip footing 120 ft long, 24 in. wide, and 12 in. thick. Assume full-height forms on both sides, with end forms priced separately. I measure the length once. I price the concrete by volume and the side forms by the area in contact with the concrete.

In STACK, I measure the length first, then check the assembly’s conversion factors as I set up the estimate items. In Quotr, I can start without those factors in place. I tell the Agent, “Use the same length to calculate the concrete volume and the formwork area for both sides.” Then I can adjust the formulas to match the details on each sheet.

### A 20 ft segment with forms on just one side

I’d mark the start and end of those 20 ft on the plan and identify the face that would be cast against soil. First I’d check the section and construction notes for permission to cast against soil. I’d deduct the form only once the contractor confirmed that field conditions allow it.

| Decision | How I handle it in STACK | How I handle it in Quotr |
| --- | --- | --- |
| Keep the full length | Split the run into 100 ft with two formed faces and 20 ft with one. Include both lengths in the concrete calculation. | Ask the Agent to keep the original 120 ft measurement and leave the concrete formula unchanged. |
| Deduct one side form | Check the number of formed faces on each segment and adjust the assembly inputs or formulas. | Specify one formed face for the marked 20 ft. Ask the Agent to show the deduction and where it applies. |
| Check the price | Expand the worksheet and check both segments for duplicate quantities or costs. | Trace the estimate rows back to the markup and formulas. Confirm that the concrete cost hasn’t changed. |

### My quantity check

| Item | Calculation in feet | Before | After |
| --- | --- | ---: | ---: |
| Concrete | 120 × 2 × 1 ÷ 27 | 8.89 CY | 8.89 CY |
| Side forms on the unchanged 100 ft | 100 × 1 × 2 | 200 SF | 200 SF |
| Side forms on the revised 20 ft | 20 × 1 × 2 changes to 20 × 1 × 1 | 40 SF | 20 SF |
| **Total side forms** | **Add the two segments** | **240 SF** | **220 SF** |

We’re still pouring all 120 ft, so the concrete stays at **8.89 CY**. If I deleted 20 ft from the measurement, I’d understate the concrete by about **1.48 CY**. Only one face, 20 ft long and 1 ft high, comes out of the formwork allowance. The bid drops by **20 SF × the applicable installed formwork rate**.

If I’m still waiting for confirmation at bid time, I include this note with the estimate.

> We’ve allowed 240 SF of side forms, with both sides formed. Please confirm whether we can cast one face directly against soil along the marked 20 ft. If confirmed, we’ll reduce the side forms to 220 SF. Concrete stays at 8.89 CY.

## 5. When the curb got shorter, I edited one line

Back on S-2, the net section of the underpinning still needed confirmation. To check how a change carried through to the estimate, I used a concrete curb with a known cross section.

The curb was 6 in. wide and 6 in. high. Both the concrete and the side forms were linked to measurement **L4**. I edited only the line on the plan. Quotr automatically updated the quantities and extended costs in both rows. The material and labor rates stayed the same.

![Before the edit, the two L4 rows show 22.59 SF of side forms and 0.21 CY of concrete.](../images/posts/quotr-concrete-curb-before.png)

*Figure 4a. The two side forms total 22.59 SF. Dividing by two faces at 0.5 ft high gives an original length of approximately 22.59 ft.*

![After the edit, the L4 rows show 16.98 SF of side forms and 0.16 CY of concrete, with costs of $104.44 and $34.26.](../images/posts/quotr-concrete-curb-after.png)

*Figure 4b. The measurement list showed 16.98 ft for L4 after the edit. Both highlighted rows reference L4.*

| Item | Original quantity | Revised quantity | Original cost | Revised cost | Decrease |
| --- | ---: | ---: | ---: | ---: | ---: |
| Side forms, both faces | 22.59 SF | 16.98 SF | $138.93 | $104.44 | $34.49 |
| Concrete | 0.21 CY | 0.16 CY | $44.34 | $34.26 | $10.08 |
| **Two-row total** | — | — | **$183.27** | **$138.70** | **$44.57** |

I checked both quantities using the revised length. The side forms came to 16.98 × 0.5 × 2 = **16.98 SF**, and the concrete came to 16.98 × 0.5 × 0.5 ÷ 27 ≈ **0.16 CY**. Both matched the quantities on screen. Shortening the curb reduced the combined cost of those two items by **$44.57**.

Before I change a bid, I decide whether the line itself should move. In the footing example, we still needed to pour those 20 ft, so I changed only the number of formed faces. The curb actually got shorter, so I edited L4 and checked both rows without retyping either quantity.

## 6. The steps I could skip in Quotr

Before handing over the bid, I work back from the estimate to the plans. I check which row carries the rebar cost in Figure 2b and follow L4 in Figure 4b to the items it affects. To cut down on repeated passes through the worksheet, I ask the Agent for a list of items to check.

> **Example prompt**
>
> Check for unlinked quantities, duplicate costs and missing rates. For each issue, show the sheet, estimate item and formula so I can verify it.

I open the marked-up plans, cost breakdown, and proposal side by side and check that all three use the same drawing revision and scope. I start with markups that have no price and priced items with no traceable quantity.

### Estimated time for the same 120 ft strip footing

These are **planning estimates** for the illustrative footing. I haven’t timed a side-by-side run. Both estimates assume the same drawing, scale, scope, and material and labor rates. In each tool, the task includes changing 20 ft to one-sided formwork, checking the costs, and exporting a marked-up plan and an itemized spreadsheet.

I’ve separated first-time library setup from the work I’d repeat on the next job.

| Task | STACK (min) | Quotr (min) | Estimated time saved with Quotr |
| --- | ---: | ---: | ---: |
| Initial library setup and configuration | 10 | 2 | 80% |
| Review the plan, check the scale, and confirm scope | 6 | 4 | 33.3% |
| Measure, mark up, and link quantities | 10 | 2 | 80% |
| Create and match items | 10 | 5 | 50% |
| Apply rates and check material and labor costs | 6 | 4 | 33.3% |
| Revise the number of formed faces once | 4 | 3 | 25% |
| Run final checks and export | 4 | 3 | 25% |
| **Repeat job, excluding setup** | **40** | **21** | **47.5%** |
| **First job, including setup** | **50** | **23** | **54%** |

For a repeat job, I estimate 40 minutes in STACK and 21 in Quotr. Of that 19-minute difference, 5 minutes come from setting up items and 8 from measuring, marking up, and linking quantities. With initial setup included, the estimated difference is 27 minutes.

This scenario assumes I need to adjust the STACK assembly and that Quotr finds usable items on the first pass. I’ve included time waiting for the Agent in each relevant step and time checking its markups in the final review. With a well-established assembly library or AI markups that need rework, the gap could narrow.

What helps me in Quotr is that I can start building items from the drawings while my library is still incomplete. When a measurement changes, I can skip re-entering quantities row by row. I’d rather spend that time checking how much concrete the underpinning adds, which face can be cast against soil, and where the rebar is priced.

## 7. Quotr and STACK for concrete takeoff, side by side

| Task | STACK | Quotr |
| --- | --- | --- |
| Prepare the cost library | Start with a prebuilt assembly and adjust materials, labor, formulas, and rates to match company practice. | Match existing company items or use the built-in catalog organized by CSI MasterFormat. |
| Create items from the plans | I measured first and then set up my items. With an existing spreadsheet, STACK IQ can also create takeoffs in bulk. | The Agent reads the drawings, lists the work, and creates items once I confirm the scope. It can flag items for review. |
| Measure and mark up | I used Volume 3D and checked endpoints as I traced. STACK also offers AI takeoff tools. | I specify the sheet and component. The Agent marks the runs, and I check for omissions and extra lines. |
| Link costs | Link items or assemblies to the takeoff and check inputs and rates in the worksheet. | Ask the Agent to link the measurement, then adjust formulas by sheet without setting up every conversion factor in advance. |
| Read a detail | Search the plan text with STACK Assist, then check detail numbers and dimension lines. | Send a screenshot, ask what a dimension refers to and where it applies, then check the drawing. |
| Reuse a measurement | Use assembly formulas to convert one length into concrete volume and formwork area. | Specify which rows share a length, then check the cross section and number of formed faces. |
| Check a revision | Review affected material and labor quantities, rates, and costs in the worksheet. | Follow the revised measurement to its linked rows and verify the formulas, quantities, and extended costs. |

## Who should handle your next takeoff?

**If you have an in-house estimator**, start by asking the Agent to separate new footings from underpinning. Check each item against the markup. If you have a cost library, match items in bulk and focus your review on specifications, quote dates, and unmatched items.

In [Quotr Software for concrete](https://quotr.ai/software/trades/concrete/), link the footing length to both the concrete and formwork rows. If one face can be cast against soil, change the number of formed faces for that segment. If the curb gets shorter, edit the line and check every cost tied to it.

[Book a Quotr demo](https://quotr.ai/contact-us/)

**If you’d like our estimating team to do the takeoff**, [send your plans for a Quotr Service quote](https://quotr.ai/service/). Include the architectural drawings, structural details, and addenda, along with your bid scope and deadline. We’ll check the limits of the new footings and underpinning, the net dimensions of the added concrete, and which faces need forms. We’ll list any assumptions you still need to confirm.

For the footing example, you’ll see the 20 ft segment on the marked-up PDF, the formwork deduction on the itemized Excel spreadsheet, and the linked measurements and formulas in the editable Quotr project.

[See what’s included in the handoff](https://quotr.ai/blog/quotr-software-vs-service/)

## Further reading

- **Quotr** — [Cost catalog](https://quotr.ai/blog/how-quotr-prices-estimates/), [bulk item matching](https://quotr.ai/blog/quotr-product-progress-faster-estimates/), [reading plans and creating items with the AI Agent](https://quotr.ai/blog/ai-agent-for-construction/), and [Takeoff Editor](https://quotr.ai/tutorials/takeoff-editor-overview/).
- **STACK** — [STACK IQ](https://support.stackct.com/hc/en-us/articles/54982330884627-Use-STACK-IQ-with-ChatGPT-and-Claude-TE), [STACK Assist](https://support.stackct.com/hc/en-us/community/posts/48751059178003-Introducing-STACK-Assist-Beta-AI-driven-search-in-your-project-plans), [scale calibration](https://support.stackct.com/hc/en-us/articles/47345135316627-Set-the-Scale-for-Accurate-Takeoffs-TE), and [takeoff measurement types](https://support.stackct.com/hc/en-us/articles/47342465568915-Takeoff-Measurement-Types).
- **STACK assemblies and pricing** — [Concrete assemblies](https://support.stackct.com/hc/en-us/articles/47345499690387-STACK-Quick-Start-Assemblies-Division-3-Concrete), [custom assemblies](https://support.stackct.com/hc/en-us/articles/47345475952403-Create-Edit-or-Delete-Custom-Assemblies-TE), [Estimate Worksheet formulas](https://support.stackct.com/hc/en-us/articles/47345589406739-Estimate-Worksheet-Overview-TE), and [assembly inputs](https://support.stackct.com/hc/en-us/articles/47345624179347-Add-or-Remove-Items-and-Assemblies-in-the-Estimate-Worksheet).
