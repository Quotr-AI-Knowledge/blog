---
title: How Quotr v2 Brings AI Collaboration to the Entire Estimating Workflow
description: See how Quotr v2 connects drawing management, AI-assisted takeoff, live estimate formulas, and client proposals in one workflow.
slug: quotr-v2-ai-collaboration-estimating-workflow
pubDate: '2026-12-09'
authors:
  - lvping-yang
tags:
  - ai-estimating
  - estimating-software
  - takeoff
  - estimating
draft: true
category:
  - software
showOn:
  - product-updates
bannerImage: ../images/posts/quotr-v2-w2-formwork-formula.jpg
bannerImageAlt: W2 wall takeoff on the drawing and its linked double-sided formwork calculation
postBannerImage: ../images/posts/quotr-v2-w2-formwork-formula.jpg
postBannerImageAlt: W2 wall takeoff on the drawing and its linked double-sided formwork calculation
---

Authors: [Lvping Yang](../authors/lvping-yang.md)

Construction estimators and general contractors (GCs) have long worked across disconnected tools. They mark up drawings and perform takeoff in standalone software, apply cost rates in Excel, and format bid proposals in Word. When multiple project changes come in, they have to reconcile the numbers across all three.

**Quotr v1** took the first step by bringing estimating online and giving it structure. **Quotr v2** brings drawings, takeoff data, cost line items, and bid proposals together in a single multimodal workspace where teams can collaborate with AI.

Six upgrades show how the estimating workflow has evolved from v1 to v2.

## 1. Manage Project Drawings in One Workspace

- **In v1,** takeoff and estimating often meant switching between local folders, third-party drawing viewers, and cost spreadsheets. Splitting drawing sets and managing revisions took extra work.
- **In v2,** drawing management is built into the workspace. You can upload, index, and switch between architectural, structural, MEP, and civil drawings directly in Quotr. The sheet index and thumbnails let estimators jump to any sheet with a click and verify details without leaving the workspace.

![Quotr drawing list with the Add files and Copy page controls](../images/posts/quotr-v2-drawing-management.png)

*Figure 1. The drawing list provides access to Add files and Copy page.*

## 2. Set Consistent Takeoff Rules with Agent Instructions

- **In v1,** estimators often relied on verbal guidance or scattered notes. Team members could interpret the same drawing differently, apply different waste factors, or make different assumptions about which costs to include.
- **In v2,** teams can record owner-specific requirements, general notes, and material-specific measurement rules in the workspace as structured **Agent instructions**. Quotr and the AI Agent use these instructions as the basis for subsequent calculations and checks, helping the team apply the same takeoff rules.

**Setting instructions.** An organization can standardize line-item names across its estimates. If a residential project calls for separate takeoffs for dwelling units and common areas, the team can save that requirement at the project level for the AI Agent to use.

![Organization, project folder, project, and personal Agent instructions in Quotr](../images/posts/quotr-v2-agent-instructions.png)

*Figure 2. Agent instructions can be set at the organization, project folder, project, and personal levels.*

## 3. Work with a Built-In AI Agent for Estimating

- **In v1,** much of the work of looking up items, entering data, and running basic calculations was manual. That took time on estimates with hundreds or thousands of line items.
- **In v2,** the built-in **AI Agent** can interpret construction drawings and use North American CSI MasterFormat classifications. It takes requests in plain language and can use Quotr’s tools to locate elements on drawings, search industry cost databases for items with labor and material rates, and price assemblies in batches. Estimators can ask it to find, add, update, or remove records directly in Quotr.

**Take an exterior wall as an example.** In the test project, we asked the AI Agent to measure a section of the exterior wall at Unit 112 on first-floor plan A-102.0. The agent returned takeoff draft D1 with a preview length of 22.88 LF (linear feet). The estimator can check the wall segment against the drawing before confirming the measurement.

![AI Agent takeoff draft D1 for the exterior wall at Unit 112](../images/posts/quotr-v2-agent-takeoff-draft.png)

*Figure 3. The AI Agent’s draft takeoff shows the sheet number, wall location, and preview length.*

## 4. Link Drawing Takeoff to Live Estimate Formulas

- **A major change in v2.** In v1 and most competing tools, measurements from drawing markups were typically copied into spreadsheets as fixed values, making it easy to miss updates after a design change. Quotr v2 links drawing takeoff directly to **live estimate formulas**.
  - Takeoff on the drawing generates live measurement tokens for counts (E), lengths (L), and areas (S).
  - A line-item quantity can reference a measurement token directly in a formula such as S7 × 1.1.
  - **The estimate updates when takeoff changes.** Adjusting an area boundary or adding count points on the drawing automatically recalculates linked quantities and their associated labor and material totals.

**Consider the W2 wall.** The parent line item references the length group L53 on the drawing, which measures 245.13 LF (linear feet), and makes that length available to child items as X99. The double-sided formwork item uses BH × X99 × 2. At a wall height of 11.25 feet and a wall length of 245.13 feet, the formula returns 5,515.43 SF (square feet) for both faces.

![W2 wall takeoff on the drawing and its linked double-sided formwork calculation](../images/posts/quotr-v2-w2-formwork-formula.jpg)

*Figure 4. W2 wall takeoff on the drawing (left) and the full double-sided formwork formula and result (right).*

## 5. Structure the Estimate with Assemblies and Groups

- **In v1,** the limited line-item hierarchy made it easy to mix physical components with the folders used to organize the estimate. This could make it harder to break down costs or roll them up consistently.
- **In v2,** the estimate hierarchy gives assemblies and groups distinct roles that reflect how construction work is priced and organized.
  - An **Assembly** represents a complete construction component. A metal stud partition, for example, can include studs, drywall, and paint. A toilet assembly can include the fixture, installation hardware, and labor. Each child quantity scales with the parent quantity using a formula such as `<factor> × X`.
  - A **Group** organizes line items by area, subcontracted trade, floor, or bid package. Quantity and cost calculations stay at the item or assembly level. This structure lets teams review totals for a large project and drill down into the underlying line items.

**Assemblies and groups in the same estimate.** The W2 concrete wall assembly includes waterstop, reinforcing steel, concrete, and double-sided formwork. The estimate is also organized by Trade and Custom Group, so the team can review subtotals by category while keeping the assembly intact.

![W2 concrete wall assembly and the Trade and Custom Group controls](../images/posts/quotr-v2-assemblies-and-groups.jpg)

*Figure 5. The W2 concrete wall assembly and its child items (left) and the estimate grouping controls (right).*

## 6. Generate a Client-Ready Bid Proposal in One Click

- **In v1,** finishing the estimate often meant re-entering its numbers and formatting them in a presentation, document, or invoicing tool. This took time and introduced the risk of transcription errors.
- **In v2,** Quotr can turn a detailed estimate into a client-facing proposal in seconds. With one click, it pulls contractor information, project details, and estimate totals into a professionally formatted proposal or bid letter with clear terms for a general contractor or owner. Teams can make adjustments in real time and refer back to earlier versions, helping them prepare bids faster.

**Creating a proposal template.** If the team already has a bid proposal it sent to a general contractor, it can open Proposal in Quotr and select that PDF or Word document as the reference for a new template.

![Quotr proposal template screen for importing a reference file](../images/posts/quotr-v2-proposal-template.jpg)

*Figure 6. The option to create a proposal template from a reference document.*

## Conclusion

From v1 to v2, Quotr has evolved from a **standalone digital tool** into an **end-to-end AI-assisted estimating platform**.

By connecting drawings, instructions, takeoff, assemblies, and client proposals, Quotr v2 reduces repetitive work for estimators and lowers the risk of missed items and calculation errors. For construction firms, this connected workflow, with AI built into the process, is redefining how teams perform digital takeoff and estimating.
