---
title: "Quotr vs. STACK: Where Quotr Saved Me Time on My First Concrete Takeoff"
description: I used Quotr and STACK to take off concrete footings. Here's where Quotr saved me time, from building an item list without a company library to checking a revised estimate.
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

I finished this concrete takeoff much faster in Quotr than in STACK. The biggest difference came before I had a company cost library. To get from a set of drawings to an estimate I could review, I spent less time looking up materials, setting up formulas, and linking measurements to line items.

Take the foundation plan. A new strip footing ran right alongside sections of existing footing that needed underpinning. I had to price them separately. I asked the Quotr AI Agent to identify both scopes, then checked the sheets it cited and the cross sections it used.

## 1. Getting started without a company cost library

On my first project in STACK, I could start with a prebuilt concrete assembly. To match the way my company prices work, I had to copy the assembly into a custom library and adjust the materials, labor, quantity formulas, and unit prices. Learning those settings while building a library took more time than tracing the footings.

In Quotr, I asked the Agent to read the drawings and build the item list. It can match items against a company library or draw from Quotr’s built-in cost catalog, organized by CSI MasterFormat. That gave me an editable first pass while I was still building my own library.

> Review S-1 and S-2. Separate new footings from underpinning. Match items from our library where available. Flag any items that use the built-in catalog for my review.

I checked the footing types, sheet references, and units first. Four types of work on this plan needed separate line items.

| Estimate item | How I measured it |
| --- | --- |
| Isolated footings, Marks A, B, and C | Count each type separately (EA). Use the dimensions for each mark to calculate concrete volume in cubic yards (CY). |
| Mark D strip footing, 16″ × 18″ | Measure the length in linear feet (LF) and apply the cross section to calculate volume in CY. |
| New continuous footing, 12″ × 16″ | Measure this run separately from Mark D and use its own cross section. |
| Underpinning of existing footings | Measure only the runs designated for underpinning. Confirm the net cross-sectional area of the added concrete before calculating volume. |

![Quotr cites S-1 and S-2 beside a draft list of concrete estimate items.](../images/posts/quotr-concrete-item-list.png)

*Figure 1. The Agent cites S-1 and S-2 on the left. On the right, a “1” in a row with no linked measurement is a placeholder. It does not represent a measured quantity.*

I also checked the drawing scale. A scale of 1/4″ = 1′-0″ corresponds to 1:48. In STACK, I can enter a custom scale under **New Scale** or use **Calibrate Scale** with a known dimension. In either tool, I measure a second known dimension to verify the scale.

## 2. From a line on the plan to a priced item

The STACK screenshots show a Mark D strip footing. The Quotr example shows underpinning. They illustrate the steps I took in each tool. The quantities cover different work, so they aren’t directly comparable.

In STACK, I created a Mark D takeoff, selected **Volume 3D**, entered a width of 16″ and a depth of 18″, and marked the start and end points on the plan. After linking the assembly, I expanded it in the **Estimate Worksheet** to check the quantities for concrete, rebar, pumping, and formwork.

![A green line marks the Mark D footing in STACK, with the Volume 3D takeoff on the left.](../images/posts/stack-mark-d-footing.png)

*Figure 2a. The green markup traces the Mark D footing. The takeoff with the 3D icon on the left records concrete volume.*

![STACK’s expanded footing assembly shows measured quantities, pricing units, and costs.](../images/posts/stack-footing-worksheet.png)

*Figure 2b. The assembly shows 0.57 m³ of concrete, or about 0.74 CY. I check both the quantity and the unit used for pricing.*

In Quotr, I handled those steps in one conversation. I selected the underpinning line item for S-2 and asked the Agent to mark both runs, total their lengths, and link the measurement to that row. I could then check the red lines against the plan and review the formula alongside them.

> Mark only the underpinning runs on S-2. Link their length to the 18″ underpinning item and show the LF-to-CY formula.

![Two red underpinning runs on S-2 feed measurement L1 into the selected estimate row.](../images/posts/quotr-underpinning-link.png)

*Figure 2c. Quotr marks both runs in red on S-2. The formula in the underpinning row on the right references L1.*

L1 is the combined length of the two runs. The Agent used a width of 12″ and a depth of 18″, giving a cross-sectional area of 1.5 square feet (SF). For 7.39 LF, the calculation is **7.39 × 1.5 ÷ 27 ≈ 0.41 CY**. Before I accept that quantity, I need to confirm whether 18″ is the full depth or just the depth of new concrete.

## 3. Reading the 4″ dimension in Detail 5

I wanted to know whether the 4″ dimension in the section referred to the slab or the footing. Sending the Agent a screenshot saved me from describing the location, copying detail numbers, and typing out the drawing notes.

In STACK, I can use STACK Assist to search the drawing text, then open the detail and follow the leader lines. In Quotr, I included the detail number and nearby callouts in the screenshot and asked the Agent to interpret the dimensions.

> In Detail 5, what does the 4″ dimension refer to? Identify the footing width, depth and formed faces. Flag anything the detail does not show.

![The Quotr Agent identifies the 4-inch slabs on grade on both sides of the footing in Detail 5.](../images/posts/quotr-detail-5.png)

*Figure 3. An excerpt from Quotr’s explanation of Detail 5.*

The Agent identified 4″ as the thickness of the slabs on grade on either side of the footing. I still needed the footing schedule and applicable details to verify the footing width, depth, and height of the side forms. Detail 5 is marked **N.T.S. (not to scale)**, so I couldn’t infer missing dimensions by measuring the image on screen.

I also needed to confirm which faces required forms. Full-height forms on both sides, forms on one side, and concrete cast against soil all produce different formwork quantities. If the drawings leave that open, I flag it for clarification and document the assumption behind my allowance.

## 4. Using one measurement for concrete and side forms

Here’s a separate example. Assume a new strip footing is 120 ft long, 24 in. wide, and 12 in. thick. Both sides require full-height forms, and I’ll price the end forms separately. I only need to measure the length once. Concrete is priced by volume and formwork by the area in contact with the concrete.

| Item | Calculation using feet | Net quantity |
| --- | --- | --- |
| Strip footing length | Add the runs with the same cross section | 120 LF |
| Concrete volume | 120 × 2 × 1 ÷ 27 | 8.89 CY |
| Formwork on both sides | 120 × 1 × 2 | 240 SF |

In STACK, I can reuse an assembly with those formulas in place. If I don’t have a suitable assembly yet, I can tell Quotr, “Use the same length to calculate concrete volume and formwork area for both sides.” Then I check the two formulas the Agent returns.

Suppose 20 ft of the footing needs forms on only one side. The concrete stays at **8.89 CY**. I deduct 20 × 1 = 20 SF from the formwork, leaving **220 SF**. I change the number of formed faces for that segment and keep the full footing length.

## 5. Checking the estimate after moving an endpoint

Back on S-2, I moved one endpoint and checked the estimate row that referenced L1. The left run went from 4′-9″ to 5′-7″. The right run stayed at 2′-7″. With the link in place, I could skip adding the two lengths again and retyping the total into the estimate.

![Before the edit, the two red runs on S-2 measure 4 feet 9 inches and 2 feet 7 inches.](../images/posts/quotr-underpinning-before.png)

*Figure 4a. Both runs are linked to the underpinning item through L1.*

![After the edit, the left run measures 5 feet 7 inches and the right run is unchanged.](../images/posts/quotr-underpinning-after.png)

*Figure 4b. The left run is 10″ longer. The formula still references L1. I need to expand the quantity field to verify the updated result.*

Based on the displayed dimensions, the extra 10″ should add about **0.046 CY** of concrete if the net cross section is 1.5 SF (10 ÷ 12 × 1.5 ÷ 27). The plan labels show lengths to the nearest inch. I use the software’s full measurement precision when checking the estimate and verify that the extended cost changed too.

In STACK, I’d also check the revised quantities in the assembly. In Figure 2b, rebar appears both as a separate takeoff and within the footing assembly. The standalone row currently shows zero cost, so seeing rebar twice doesn’t establish a double charge. Before adding a rate, I’d confirm which row carries the rebar cost.

For a final check in Quotr, I ask the Agent to flag anything I need to trace back to the plan.

> Check for unlinked quantities, duplicate costs and missing rates. For each issue, show the sheet, estimate item and formula so I can verify it.

Before submitting a bid, I check that the marked-up plans, cost breakdown, and proposal all use the same drawing revision and scope. I start with two potential gaps: markups with no cost attached and priced items with no traceable quantity.

## 6. Where Quotr saves time for new and experienced estimators

If you’re new to takeoff software, you can start with the construction terms you already use. Ask the Agent which footings are new and which runs need underpinning. Then ask it to mark the plan and show the calculations. You can check each step by following the red lines on the drawing and the formulas in the estimate.

Independent estimators and small contractors can start with the built-in catalog for a preliminary estimate, then adjust prices using local quotes. Teams with an established library can have the Agent match items in batches against historical rates and supplier quotes. That leaves more time to check specifications, quote dates, and unmatched items.

For me, the biggest time savings came from handing off the setup, markup, and linking. I could get to the decisions that affect the bid sooner. Did I capture the right underpinning runs? How many faces need forms? Am I paying for the same rebar twice?

## STACK and Quotr side by side

| Task | STACK | Quotr |
| --- | --- | --- |
| Prepare the cost library | Start with a prebuilt assembly. For custom work, copy it to your library and adjust materials, labor, and formulas. | Use your company library or select items from the built-in catalog organized by CSI MasterFormat. |
| Create items | STACK IQ can create takeoffs in bulk from an existing spreadsheet and link assemblies. | The Agent reads the drawings, lists the work, and creates items in batches once you confirm the scope. |
| Mark the plans | I used Volume 3D for Mark D. STACK also offers AI Takeoff tools. | Ask the Agent to mark specific underpinning runs, then check and adjust the endpoints. |
| Link costs | Attach an Item or Assembly to a takeoff and check quantities and rates. | Select the estimate row and ask the Agent to link the measurement ID and show the formula. |
| Check a detail | Find searchable text with STACK Assist, then verify it on the detail. | Ask follow-up questions about dimensions and where the detail applies, then verify against the drawing. |
| Reuse measurements | Use assembly formulas to calculate multiple quantities and check the inputs. | Ask the Agent to use one measurement for concrete volume and formwork area. |
| Review changes | Check quantities and costs in the worksheet. STACK IQ can read estimate snapshots. | Trace the estimate row back to the markup and check the linked formula, revised quantity, and cost. |

## Try it on a foundation plan you know

Pick the same footing run in both tools. Use the same scale, scope, and pricing rules. Time each step separately as you create items, mark the plan, link quantities, and check the estimate. Once you can trace each quantity to the drawing and verify the price in both tools, compare your total time.

[Try Quotr for concrete takeoffs](https://quotr.ai/software/trades/concrete/) · [Book a demo](https://quotr.ai/contact-us/)

## References

- [Quotr’s built-in cost catalog and company data imports](https://quotr.ai/blog/how-quotr-prices-estimates/) · [AI bulk item matching](https://quotr.ai/blog/quotr-product-progress-faster-estimates/) · [Custom assemblies in STACK](https://support.stackct.com/hc/en-us/articles/47345475952403-Create-Edit-or-Delete-Custom-Assemblies-TE)
- [Quotr concrete takeoff](https://quotr.ai/software/trades/concrete/) · [Takeoff Editor guide](https://quotr.ai/tutorials/takeoff-editor-overview/) · [Reading plans and creating items with the Quotr AI Agent](https://quotr.ai/blog/ai-agent-for-construction/)
- [Setting the scale in STACK](https://support.stackct.com/hc/en-us/articles/47345135316627-Set-the-Scale-for-Accurate-Takeoffs-TE) · [Measurement types](https://support.stackct.com/hc/en-us/articles/47342465568915-Takeoff-Measurement-Types) · [Concrete assemblies](https://support.stackct.com/hc/en-us/articles/47345499690387-STACK-Quick-Start-Assemblies-Division-3-Concrete)
- [STACK IQ capabilities](https://support.stackct.com/hc/en-us/articles/54982330884627-Use-STACK-IQ-with-ChatGPT-and-Claude-TE) · [Plan search with STACK Assist](https://support.stackct.com/hc/en-us/community/posts/48751059178003-Introducing-STACK-Assist-Beta-AI-driven-search-in-your-project-plans) · [Estimate Worksheet](https://support.stackct.com/hc/en-us/articles/47345624179347-Add-or-Remove-Items-and-Assemblies-in-the-Estimate-Worksheet)
