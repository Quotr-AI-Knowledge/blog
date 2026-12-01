---
title: "How Area Paint Selects an Area in One Click"
description: I got tired of tracing rooms by hand, so I built Area Paint. It
  splits a sheet into cells you paint, and Resegment area re-splits the one
  patch the first pass gets wrong.
slug: introducing-area-paint
pubDate: 2026-11-06T12:30:00-08:00
authors:
  - jaron-erba
tags:
  - takeoff
  - estimating-software
  - ai-estimating
draft: true
category:
  - software
showOn:
  - product-updates
# Uncomment after the files are in public/images/posts/. See the screenshot brief below.
# bannerImage: ../images/posts/area-paint-card.png
# bannerImageAlt: Area Paint with several rooms painted on a floor plan
# postBannerImage: ../images/posts/area-paint-hero.png
# postBannerImageAlt: Area Paint on a plan sheet in the Quotr editor
# shareImage: ../images/posts/area-paint-card.png
llmsTxt: "Area Paint in Quotr splits a plan sheet into enclosed areas. You paint
  the ones that belong to a scope, draw a line across a door when two rooms
  merge, outline anything the split missed, and use Resegment area to re-split
  one rectangle at a higher resolution. Confirm places each group on the
  takeoff with area and perimeter."
schemaJsonLd: >-
  {"@context":"https://schema.org","@graph":[
   {"@type":"BlogPosting","@id":"https://quotr.ai/blog/introducing-area-paint/#article","headline":"How Area Paint Selects an Area in One Click","description":"I got tired of tracing rooms by hand, so I built Area Paint. It splits a sheet into cells you paint, and Resegment area re-splits the one patch the first pass gets wrong.","author":{"@type":"Person","name":"Jaron Erba","url":"https://www.linkedin.com/in/jaron-erba/","worksFor":{"@type":"Organization","name":"Quotr.ai","url":"https://quotr.ai/"}},"publisher":{"@type":"Organization","name":"Quotr.ai","logo":{"@type":"ImageObject","url":"https://quotr.ai/images/logos/quotr-logo.png"}},"datePublished":"2026-11-06","dateModified":"2026-11-06","mainEntityOfPage":{"@type":"WebPage","@id":"https://quotr.ai/blog/introducing-area-paint/"}},
   {"@type":"FAQPage","@id":"https://quotr.ai/blog/introducing-area-paint/#faq","mainEntity":[
    {"@type":"Question","name":"What does Area Paint do?","acceptedAnswer":{"@type":"Answer","text":"Area Paint splits the current plan sheet into enclosed areas. You paint the cells that belong to one scope, name that group, and confirm. Quotr places the group on the takeoff as an area with a perimeter, using the sheet's scale."}},
    {"@type":"Question","name":"What does Resegment area do?","acceptedAnswer":{"@type":"Answer","text":"Resegment area re-splits a rectangle you drag, at a higher resolution, and merges those finer cells back into the page. The rest of the sheet stays as it was. A page holds eight of these closer views, and a rectangle that is too large asks you to draw a smaller one."}},
    {"@type":"Question","name":"What is paint confidence?","acceptedAnswer":{"@type":"Answer","text":"Paint confidence is a 0 to 100 percent control. Lower values let the selection cross weaker and more distant lines, so a thick wall holds longer than a thin one. Higher values select only the cell under the cursor. Keys 1 through 0 jump from 0 to 100 percent. Left and Right move it by 1 percent."}},
    {"@type":"Question","name":"What if a door joins two rooms into one area?","acceptedAnswer":{"@type":"Answer","text":"Draw fill separator puts a line across the doorway or gap so paint stops there. Shift locks the line horizontal or vertical. You can also add an area manually by clicking corners or dragging a rectangle, and drag a point to curve it."}}
   ]}
  ]}
---
Authors: [Jaron Erba](../authors/jaron-erba.md)


<!--
SCREENSHOT BRIEF
Drop files in public/images/posts/. Paths below already point there.
The article column is 46rem (736px). Export at 2x so type stays sharp.
Hero is a short cover strip (160px, 192px, then 224px tall), then blurred, so do not put the only readable UI there.

1. area-paint-card.png
   1920 x 1080 (16:9). Listing card and social share.
   Painted floor plan, three or four group colors, editor chrome in frame.
   Keep the action in the center. A thumbnail crops hard.

2. area-paint-hero.png
   2400 x 800. Wide crop, subject in the vertical middle.
   Same scene as the card is fine if the middle band still reads.
   This image is blurred on the post. It sets color, it does not teach the UI.

3. area-paint-split.png
   1600 x 1000. Full column.
   Area paint open on "Split the page", or the moment the cells appear
   with the "areas ready" line. Sheet plus the side panel.

4. area-paint-paint-select.png
   1600 x 1000. Full column. This is the main shot.
   "Paint to select", a drag across one room, Paint confidence slider visible.

5. area-paint-groups.png
   1600 x 1000. Full column.
   Two or three named groups with color swatches, "Paint areas" and
   "Add area manually" visible.

6. area-paint-separator.png
   1200 x 900. Half column, paired with shot 7.
   "Draw fill separators", a line across a doorway.

7. area-paint-manual.png
   1200 x 900. Same pixel size as shot 6.
   Add area manually, a point dragged into a curve.

8. area-paint-resegment-before.png
   1400 x 1050. Paired with shot 9. Match zoom, sheet, and crop.
   "Resegment area" pressed, rectangle on a dense room (toilet room, unit, stair).

9. area-paint-resegment-after.png
   1400 x 1050. Same frame as shot 8 after the finer cells land.

10. area-paint-placed.png
    1600 x 1000. Full column.
    Confirmed polygons on the sheet, area and perimeter visible in the takeoff.

Optional. area-paint-loop.mp4
    1920 x 1080, 16:9, under 20 seconds.
    Paint one room, draw a separator, resegment a tight corner, confirm.

After the files are in, uncomment the image lines and the banner fields, then set draft to false.
-->

I built Area Paint. It lives in the takeoff editor, next to the other AI tools.

The job I wanted to get rid of is the one where you click your way around a room. A floor finish, a ceiling, a slab, anything priced by the square foot. The walls almost close, then a door or a break line leaves a gap, and you are back to dropping corners. I wanted the sheet to show up already cut into the regions the lines enclose, including the space around them, so the work left is painting which of those regions belong together.

Open **Area paint** and it starts splitting the page on its own. While that runs, the panel says "Finding enclosed areas…". When it finishes, you get the cells and a count of how many are ready. Paint the ones that make the room, name the group, and confirm. What I place on the sheet is the area and the perimeter, from the scale already on the drawing.

The control I care most about is the one I added after the first version had been out for a while. The whole page gets one split. Some corners need a closer one. **Resegment area** is that closer look, on a rectangle you draw, with the rest of the page left alone.

<!--
IMAGE 3. public/images/posts/area-paint-split.png, 1600 x 1000.
Split the page, cells on the sheet, side panel in frame.
Uncomment when the file is in place:

![Quotr splitting a plan sheet into enclosed areas](../images/posts/area-paint-split.png)
-->

## How I set up the painting

**Paint to select** is a drag across the cells you want. A click takes that cell and anything it fully surrounds, so a column or a chase inside a room comes along without a second pass. Hold Ctrl or Cmd and click or drag when you grabbed too much. Undo and redo stay on the keyboard, Ctrl or Cmd+Z, and Shift+Z or Ctrl or Cmd+Y. I left them off the panel on purpose. Your hand is already on the sheet.

Each group gets a color and a name. **Add new group** when the next scope is a different finish. **Paint areas** puts you back on the brush for that group. **Clear selection** drops whatever you have not committed. I capped a page at sixteen groups. Past that, the list is no longer something you can scan.

<!--
IMAGE 4. public/images/posts/area-paint-paint-select.png, 1600 x 1000.
Drag in progress, Paint confidence visible. This is the main shot.
Uncomment when the file is in place:

![Painting a room from the cells Area Paint found](../images/posts/area-paint-paint-select.png)
-->

**Paint confidence** is the slider from 0% to 100%, and it is the judgment call I did not want to hide. Lower, and the selection will cross a weaker line or one that sits a little farther off, so a thick wall holds and a thin one gives. Higher, and you only get the cell under the cursor. Dragging a slider while you are also dragging on the drawing is awkward, so I put the range on the number row. 1 through 0 jumps from 0% to 100%. Left and Right move it by 1%.

<!--
IMAGE 5. public/images/posts/area-paint-groups.png, 1600 x 1000.
Named color groups, Paint areas, Add area manually.
Uncomment when the file is in place:

![Named color groups for separate area scopes](../images/posts/area-paint-groups.png)
-->

## The two ways the first split gets it wrong

A doorway welds two rooms into one cell, because the wall stops and the line does not. **Draw fill separator** is the line I have you drop across that gap so the paint stops there. Shift locks it flat or upright. Ctrl or Cmd-click takes a line back off. **Save fill separators**, then **Back to paint**.

Some regions are never a cell at all. **Add area manually** is for those. Click the corners, or drag a rectangle. If the wall bows, drag a point and it curves. Enter, or a double-click, closes it. If you draw over a patch that is already claimed, I leave the area that got there first.

<!--
IMAGE 6 and 7. Pair, same pixel size, 1200 x 900 each.
public/images/posts/area-paint-separator.png: Draw fill separators, line across a doorway.
public/images/posts/area-paint-manual.png: Add area manually, a point dragged into a curve.
Uncomment when both files are in place:

<div class="image-grid-2">
  <img src="../images/posts/area-paint-separator.png" alt="A fill separator drawn across a doorway so two rooms stay separate" />
  <img src="../images/posts/area-paint-manual.png" alt="A manual area with a point dragged into a curve" />
</div>
-->

## Why I added Resegment area

One split for the whole sheet is the right call for most of a floor plan, and the wrong call for the busy corner. A unit plan, a toilet room, a stair, a patch full of furniture. The cells come back large, and painting them takes the neighbor with them.

I did not want a second pass over the entire page for that. **Resegment area** is a rectangle you drag. Shift locks it to a square. When you let go, I capture that patch and run the same split again, closer in, then merge the finer cells back into the page. Anything you already painted outside that rectangle stays where it was. Click the button again, or press Escape, and you are back to painting.

A rectangle that is too big to look at that closely asks you to draw a smaller one. A page holds eight of these closer views. I put the cap there so one sheet cannot collect an unbounded pile of them. After eight, the button tells you the page is full.

<!--
IMAGE 8 and 9. Pair, same zoom, same sheet, same crop, 1400 x 1050 each.
public/images/posts/area-paint-resegment-before.png: Resegment area pressed, rectangle on a dense room.
public/images/posts/area-paint-resegment-after.png: the same frame after the finer cells land.
Uncomment when both files are in place:

<div class="image-grid-2">
  <img src="../images/posts/area-paint-resegment-before.png" alt="Resegment area with a rectangle drawn around a dense room" />
  <img src="../images/posts/area-paint-resegment-after.png" alt="The same room after Resegment area split it into finer cells" />
</div>
-->

## What I place when you hit confirm

**Confirm** counts the groups that actually have something painted. I convert those and drop them on the sheet. Each one carries its area and its perimeter. After that they are ordinary takeoff marks, and you check them the same way you check anything else you drew.

<!--
IMAGE 10. public/images/posts/area-paint-placed.png, 1600 x 1000.
Confirmed polygons on the sheet, area and perimeter visible in the takeoff.
Uncomment when the file is in place:

![Confirmed Area Paint groups on the sheet with area and perimeter](../images/posts/area-paint-placed.png)
-->

## Where it still needs you

It follows the lines on the sheet you opened. An edge that never closes still needs a separator, or an outline you draw yourself. The closer split reads the lines inside the rectangle you picked. And I keep you on that sheet until you confirm or close the workspace, so the split and the page stay on the same drawing.

That is the whole thing I built. Split the page, paint what belongs together, resegment the corner that came back too coarse, confirm.

## FAQ

**What does Area Paint do?**
It splits the sheet you have open into enclosed areas. You paint the cells that belong to one scope, name the group, and confirm. I place that group on the takeoff with an area and a perimeter, from the sheet's scale.

**What does Resegment area do?**
It re-splits a rectangle you drag, at a higher resolution, and merges those finer cells back into the page. The rest of the sheet stays as it was. A page holds eight of those closer views. A rectangle that is too large asks you to draw a smaller one.

**What is paint confidence?**
The 0% to 100% slider. Lower, and the selection crosses a weaker or more distant line, so a thick wall holds longer than a thin one. Higher, and you only get the cell under the cursor. Keys 1 through 0 jump the range. Left and Right move it by 1%.

**What if a door joins two rooms?**
Draw a fill separator across the opening so the paint stops there. Shift locks the line. If the region was never a cell, add it by hand: click the corners or drag a rectangle, and drag a point if it needs to curve.

## Try it on a sheet you already know

The sheet I would start with is a floor plan you have traced before. A few ordinary rooms, and one tight corner that always merges. [Start a free trial](https://quotr.ai/sign-up) or [book a 30-minute demo](https://quotr.ai/book-demo) and bring that one.

***

## About Quotr.ai

Quotr.ai is an AI-powered construction estimation, takeoff, and procurement platform built for subcontractors, general contractors, and developers. Backed by Llama Ventures and based in San Francisco. Learn more at [quotr.ai](https://quotr.ai/). The platform has three parts: **Quotr Software** (AI takeoff, estimating, and bidding), **Quotr Service** (done-for-you cost estimates, takeoffs, and pro formas), and **Quotr Procurement** (factory-direct materials delivered door-to-door).
