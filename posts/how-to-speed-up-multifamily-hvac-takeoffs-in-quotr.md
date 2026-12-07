---
title: How to Speed Up Multifamily HVAC Takeoffs in Quotr
description: A multifamily HVAC takeoff often starts with four or more enlarged unit
  plans on one sheet. Here is how to define the scope, set measurement and naming
  rules, run a single Agent prompt, and review the markups before extending
  quantities by unit count.
slug: how-to-speed-up-multifamily-hvac-takeoffs-in-quotr
pubDate: 2026-12-07T00:00:00-08:00
authors:
  - quotr-ai
tags:
  - hvac
  - takeoff
  - ai-estimating
  - preconstruction
  - estimating
draft: false
category:
  - software
showOn:
  - industry-insights
bannerImage: ../images/posts/quotr-ai-multifamily-hvac-unit-plans.png
bannerImageAlt: Quotr AI Agent and four enlarged unit plans on one mechanical sheet
postBannerImage: ../images/posts/quotr-ai-multifamily-hvac-unit-plans.png
postBannerImageAlt: Quotr AI Agent and four enlarged unit plans on one mechanical sheet
---
Authors: [Quotr.ai](../authors/quotr-ai.md)

**Short answer:** A multifamily HVAC takeoff often starts with a sheet of enlarged unit plans. The same exhaust fan may appear in several details, but the duct lengths and fitting counts can vary from one layout to the next. The Quotr AI Agent can mark up each detail separately using the estimator’s measurement rules, symbols, and naming conventions. In the example below, this saved considerable markup time. Most of the estimator’s work went into checking lengths, count locations, and unit assignments.

On a typical mechanical plan, an estimator traces each duct run, switches to a count tool, and marks elbows, transitions, dampers, equipment, and air devices. Each change in category may require a different symbol and measurement name. When several unit plans share a sheet, the estimator also has to keep identical tags, such as EF-1, separate by unit type.

With Quotr, the estimator can describe those decisions in one prompt. The Agent measures straight duct by length, counts individual components, and applies the specified symbols and names to each unit plan. The same instructions can carry over to the next sheet. This guide shows how to define the scope, complete missing markups, and check the quantities before applying unit counts.

## Define Which Unit Plans to Include

A mechanical sheet may show one enlarged unit plan or several. Specify whether the Agent should work on one detail, every unit plan on the current sheet, or all unit plans across a set of sheets.

![Quotr AI Agent and four enlarged unit plans on the same mechanical sheet](../images/posts/quotr-ai-multifamily-hvac-unit-plans.png)

Figure 1. The Quotr AI Agent and four enlarged unit plans on the same mechanical sheet.

In Figure 1, S1.0 is at the upper right. Its alternate, S1.0 ALT, is directly below it. A takeoff for S1.0 alone covers only the upper-right detail. A full-sheet takeoff also includes S1.0 ALT, S1.1, and S2.0. For a takeoff that spans several sheets, identify the sheet numbers or page range in the prompt.

Table 1. Three ways to define the takeoff scope.

| Scope | Details to include |
| --- | --- |
| One unit type | S1.0 only, at the upper right of the current sheet. |
| Current sheet | S1.0, S1.0 ALT, S1.1, and S2.0 as four separate layouts. |
| Multiple sheets | Every unit detail on the specified sheets. Retain the full unit type and source sheet. |

The sheet range tells the Agent where to look. The full unit type tells the estimator where each quantity belongs. Even if S1.0 and S1.0 ALT both use fan EF-1, separate entries let the estimator check each count against its source detail and apply the correct number of units later.

### Set Measurement and Naming Rules by Category

Specify how to measure each item and which details to retain in its name. Trace straight duct along the route shown and record the length in linear feet (LF). Count elbows, transitions, branch fittings, dampers, equipment, and air devices at their individual locations. This keeps duct footage and fitting counts separate in the estimate.

For example, where a 6-inch round exhaust duct connects to a 4-inch round duct through a reducer, record two lengths and one fitting. Label each straight run by system and diameter. Record both diameters on the reducer. During review, check that the length measurements break at the size change and that the reducer has its own count.

One useful naming convention is “Unit Type | Category | Size or Tag.” Under this convention, the exhaust fans are `S1.0 | Equipment | EF-1` and `S1.0 ALT | Equipment | EF-1`. Both can use the same fan symbol. The unit prefix keeps the counts separate.

Table 2. Measurement methods and sample names for HVAC items.

| Category | Measurement method | Sample measurement name |
| --- | --- | --- |
| Straight duct | Measure length by system and size in LF. | S1.0 \| Duct \| Exhaust Ø4″ |
| Fittings | Count elbows, transitions, and branch fittings by type and size. | S1.0 \| Fitting \| Exhaust Reducer Ø6″ to Ø4″ |
| Dampers | Count by type or tag using a damper symbol. | S1.0 ALT \| Damper \| FSD |
| Equipment | Count by equipment tag. | S1.0 \| Equipment \| EF-1 |
| Air devices | Count by device tag using a separate symbol. | S1.0 \| Air Device \| SG-1 |

With consistent names and symbols, the estimator can review everything in one dwelling or compare a specific item across several layouts before pricing it.

## Combine the Rules in One Agent Prompt

On a project with many repeated layouts, the measurement methods, category symbols, and naming conventions usually stay the same across sheets. The estimator can reuse the prompt and update the sheet and unit references as the scope changes.

The four details in Figure 1 share several HVAC components, but their duct routes, fitting counts, and equipment locations vary. The prompt therefore asks the Agent to measure each layout independently and retain its full designation.

### Example Prompt for All Four Unit Plans

> Complete the HVAC takeoff for all four unit types shown on the current drawing page, including S1.0, S1.0 ALT, S1.1, and S2.0.
>
> Identify the boundaries of each unit detail and perform the takeoff independently for each unit type. Use the full unit type designation as the prefix for all measurement names.
>
> Measure all ductwork in linear feet using the applicable drawing scale. Separate duct measurements by system, shape, and size. Create separate measurements wherever the duct size or system changes.
>
> Identify and count all duct fittings, including elbows, transitions, and branch connections. Record the applicable system, fitting type, and dimensions.
>
> Count all dampers, HVAC equipment, air devices, and louvers individually. Use the equipment tags, device designations, and dimensions shown on the drawings.
>
> Use a consistent color and marker symbol for each category across all unit types. Follow any supplied symbol preferences. Name each measurement using Unit Type | Category | Size or Tag. Include the system where applicable.
>
> Keep measurements separated by unit type, even when different units contain identical equipment tags or duct sizes. Treat alternate unit layouts as separate unit types.
>
> Upon completion, summarize the unit types and item categories processed. Identify any remaining unmarked areas, incomplete measurements, or items requiring clarification. Do not assume missing dimensions or specifications.

The prompt covers the scope, unit boundaries, measurement methods, symbols, names, and completion report. Estimators can specify a color and symbol for each category and arrange the fields in the same order used in their estimating worksheets.

If the estimate already groups equipment by tag, shorter names such as S1.0 EF-1 and S1.0 ALT EF-1 also work. The same prefix distinguishes exhaust elbows of identical size in different layouts. Figure 2 shows this shorter convention.

### Finish Incomplete Markups with a Follow-Up Prompt

On a large set of plans, the first pass may cover only part of the requested scope. A detail may have duct lengths and equipment counts but still lack fittings, dampers, or air devices. An entire unit plan may remain untouched. In other cases, the item is visible but the drawing does not establish its size.

Compare the existing marks with the completion summary. Identify the remaining work and ask the Agent to retain valid measurements, reuse the original symbols and names, and add only missing items.

Use the following prompt when work has started on all four details and the remaining gaps still need to be identified.

#### Follow-Up Prompt

> Review the existing HVAC takeoff for all four unit types on the current page and continue with any remaining unmarked items.
>
> Compare the existing measurements against each unit detail. Identify and add any missing duct runs, fittings, dampers, equipment, air devices, and louvers.
>
> Preserve all existing valid measurements and avoid duplicate markings. Follow the same naming conventions, colors, marker symbols, and measurement rules used in the previous task.
>
> If any item cannot be identified or measured with confidence, list it separately with its unit type, drawing location, and the information requiring clarification.
>
> Provide a summary of the additional measurements created and any outstanding items requiring manual review.

When the gap is known, narrow the request. For example, if S1.0 ALT already has complete duct and equipment measurements, ask the Agent to add only the missing elbows, transitions, and dampers in that detail.

Table 3. Follow-up prompts for unfinished work and items that need clarification.

| Remaining scope | Sample follow-up prompt |
| --- | --- |
| Part of a sheet | Continue the HVAC takeoff for all remaining unmarked items on the current page. |
| Entire unit plans | Complete the HVAC takeoff for S1.1 and S2.0 using the previously established measurement and naming rules. |
| Items in one detail | Complete the missing elbows, transitions, and dampers in S1.0 ALT. Preserve all existing measurements. |
| One category across layouts | Review all unit details on the current page and add any missing exhaust louvers. |
| Inconsistent names or symbols | Review and standardize the measurement names and marker symbols according to the previously defined conventions. |
| Unclear specifications | List all items with unclear dimensions or designations, including their unit types and drawing locations, for manual review. |
| Additional sheets | Apply the same HVAC takeoff rules to the remaining specified unit plan sheets. Keep all measurements separated by unit type. |

For a takeoff that spans several sheets, keep a brief record after each pass. List the sheets, unit types, and categories covered, what was added, and what still needs review. If a dimension is missing, a tag is unclear, or two details disagree, include the sheet, unit type, and location so the estimator can return to the item.

This lets the estimator continue the takeoff over several passes without redefining the categories, symbols, or names. As the number of sheets grows, more of the review time can go toward resolving drawing questions and checking quantities.

## Review the Markups and Quantities by Unit Type

Compare the duct paths and count markers on the drawing with the entries in the Measurement list. Colors and symbols help distinguish categories on the plan. The unit prefix identifies which layout each entry belongs to.

In Figure 2, S1.0 and S1.0 ALT each have an EF-1 exhaust fan and a 14″ × 8″ exhaust louver. The list keeps those counts separate. It also shows two 4-inch exhaust elbows for S1.0 and three for S1.1. Trace the exhaust runs on both details to verify the difference.

![HVAC markups for four unit types and the matching counts in the Measurement list](../images/posts/quotr-ai-multifamily-hvac-unit-markups-counts.png)

Figure 2. HVAC markups for four unit types and the corresponding counts in the Measurement list.

Check measurement accuracy, completeness, and unit assignment. Pay particular attention to changes in duct size, branch connections, and similar layouts with alternate designations.

Table 4. Checks before using the marked quantities in an estimate.

| Item | What to check |
| --- | --- |
| Ductwork | Scale, system, shape, size, route, and measured length. |
| Fittings | Type, size, location, and count of elbows, transitions, and branch connections. |
| Dampers | Type, size, location, and count. |
| Equipment | Tags, equipment types, locations, and counts. |
| Air devices and louvers | Device tags, louver sizes, system designations, and counts. |
| Unit assignment | Full unit designation, including any alternate suffix. |
| Consistency | Units of measure, names, colors, and symbols for comparable items. |

An item assigned to the wrong unit type can leave the sheet total unchanged. The error shows up when the two layouts occur a different number of times in the building.

Once the estimator corrects the markups, the takeoff provides quantities for one dwelling of each type, organized by category. In this example, the Agent handled most of the tracing, counting, symbol selection, and naming. The estimator reviewed the results and corrected exceptions before extending the quantities.

## Calculate Project Quantities from the Unit Takeoff

One enlarged plan can represent many dwellings. Use the floor plans and unit schedule to establish how many times each layout occurs. Check which dwellings use an alternate before applying the count for the standard layout.

Two unit types may use the same equipment and duct sizes but require different quantities per dwelling. Keeping the full unit designation on each measurement lets the estimator match those quantities to the unit schedule without separating a combined sheet total by hand.

Tables 5 and 6 use the four unit labels from the drawings. The unit counts and takeoff quantities are illustrative.

Table 5. Number of dwellings and HVAC quantities per dwelling.

| Unit type | Units | 4″ exhaust<br>duct (LF) | 4″ exhaust<br>elbows | EF-1<br>fans | 14″ × 8″ exhaust<br>louvers |
| --- | --- | --- | --- | --- | --- |
| S1.0 | 20 | 24 | 2 | 1 | 1 |
| S1.0 ALT | 8 | 18 | 2 | 1 | 1 |
| S1.1 | 15 | 28 | 3 | 1 | 1 |
| S2.0 | 12 | 22 | 2 | 1 | 1 |

For each item and size, multiply the quantity in one dwelling by the number of dwellings of that type. Add the subtotals across unit types.

Total quantity = Σ (quantity per dwelling × number of dwellings of that type)

For example, the four layouts require the following total length of 4-inch exhaust duct.

24 × 20 + 18 × 8 + 28 × 15 + 22 × 12 = 1,308 LF

Apply the same calculation to fittings, equipment, and air devices. Table 6 shows the extended quantities.

Table 6. HVAC quantities after applying the number of dwellings of each type.

| Unit type | Units | 4″ exhaust<br>duct (LF) | 4″ exhaust<br>elbows | EF-1<br>fans | 14″ × 8″ exhaust<br>louvers |
| --- | --- | --- | --- | --- | --- |
| S1.0 | 20 | 480 | 40 | 20 | 20 |
| S1.0 ALT | 8 | 144 | 16 | 8 | 8 |
| S1.1 | 15 | 420 | 45 | 15 | 15 |
| S2.0 | 12 | 264 | 24 | 12 | 12 |
| Total | 55 | 1,308 | 125 | 55 | 55 |

Check the floor plans and design notes for exceptions on individual floors. Measure common-area ductwork, shared risers, rooftop equipment, and other work outside the unit details separately. Check the limits of each run where the unit system connects to shared ductwork.

Keeping quantities by unit type also simplifies revisions. If only the number of dwellings changes, update the multiplier. If a duct route or equipment layout changes, revise the affected measurements and recalculate the subtotal. Quantities for unaffected layouts can stay in place.

This distinction becomes more useful as the project grows. The same unit references used for markup review carry through to pricing and subsequent design changes.

## Apply the Same Approach to Electrical and Plumbing Takeoffs

Electrical and plumbing plans use different symbols and units of measure, but the same sequence applies. Identify the unit detail, classify and name the measurements, then extend the reviewed quantities by the number of dwellings.

A typical electrical unit plan includes light fixtures, lighting controls, receptacles, and other devices. Two layouts may use the same fixture types and receptacle specifications in different numbers or locations. Repeatedly switching symbols, entering tags, and sorting counts by unit can take considerable time across a large set of plans.

Use the electrical legend and estimating categories to define the Agent’s instructions. Group fixtures by type, controls by switch or sensor type, and receptacles by function and rating. Retain the unit prefix on each entry. For plumbing, measure pipe by system and size and count fixtures by tag.

Table 7. Sample measurement names across trades. In the HVAC examples, EA means exhaust air.

| Trade | Category | Measurement basis | Sample name |
| --- | --- | --- | --- |
| HVAC | Ductwork | Length by system and size | S1.0 EA Duct Ø4″ |
| HVAC | Fittings | Count by type and size | S1.0 EA Elbow Ø4″ |
| HVAC | Equipment | Count by tag | S1.0 EF-1 |
| Electrical | Lighting | Count by fixture type | S1.0 Light A |
| Electrical | Lighting Control | Count by control type | S1.0 Occupancy Sensor |
| Electrical | Power | Count by function and rating | S1.0 GFCI Receptacle |
| Plumbing | Piping | Length by system and size | S1.0 CW Pipe ½″ |
| Plumbing | Plumbing Fixtures | Count by fixture type and tag | S1.0 Water Closet WC-1 |

The same method applies to hotel rooms, student housing, and other buildings with repeated layouts. Where similar rooms have different fixtures or equipment, keep a separate designation and count for each variant.

## Where the Quotr AI Agent Saves Time

Even when duct sizes, equipment tags, and measurement methods are clear, a manual takeoff still requires tracing each run, placing each count, switching symbols, and naming the entries. Sorting those measurements by unit adds another task as the number of layouts grows.

With the Quotr AI Agent, estimators can specify their usual measurement and naming conventions once and reuse them across comparable details. That leaves more time to check the drawings, verify quantities, and resolve conditions that apply to only some units.

In this multifamily HVAC takeoff, the Agent completed most routine markups from the initial and follow-up prompts. The estimator’s work centered on checking the results, filling gaps, and correcting misidentified items. This made the unit plans noticeably faster to process than marking each item manually.

The benefit carries through to the estimate. A fan such as EF-1 can use the same symbol on every sheet while retaining a separate count for each layout. When the unit mix changes, the estimator can update the affected quantities without sorting the original markups again.