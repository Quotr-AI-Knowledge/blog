# Blog archive metadata

This folder is a read-only archive of the Quotr blog. It is not built or deployed. When you add or edit a post, write the metadata in the shape below so the file links to its author and its images.

Posts live in `posts/`. Authors live in `authors/<id>.md`. Images live in `images/posts/`.

## Post frontmatter

Start every post with this block. Quote a value when it contains a colon. Wrap a long `description` by indenting the next lines.

```yaml
---
title: 12 Construction Estimating Mistakes to Avoid in 2026 | Quotr.ai
description: Don't let workflow gaps sink your margin. Discover the 12
  construction estimating mistakes we see most in 2026 and how to fix them using
  AI-native tools like Quotr.ai
slug: construction-estimating-mistakes-to-avoid
pubDate: 2026-05-07T18:19:00-04:00
authors:
  - quotr-ai
tags:
  - takeoff
  - preconstruction
  - ai-estimating
  - construction-costs
  - estimating
draft: false
category:
  - software
showOn:
  - industry-insights
bannerImage: ../images/posts/construction-estimating-mistakes-to-avoid.jpg
bannerImageAlt: quotr.ai construction estimating mistakes to avoid
postBannerImage: ../images/posts/construction-estimating-mistakes-to-avoid.jpg
postBannerImageAlt: quotr.ai construction estimating mistakes to avoid
---
Authors: [Quotr.ai](../authors/quotr-ai.md)
```

The `Authors:` line sits on its own, immediately after the closing `---`, before the article. It is a markdown link, not a frontmatter field. List authors in the same order as `authors`, separated by commas.

### Fields

| Field | What to write |
| --- | --- |
| `title` | The article headline. |
| `description` | One or two sentences saying what the article covers. |
| `slug` | Public URL slug. Lowercase letters, numbers, and hyphens only, for example `construction-estimating-mistakes-to-avoid`. It can differ from the filename. |
| `pubDate` | Publish time as `YYYY-MM-DD` or `YYYY-MM-DDTHH:MM:SS±HH:MM`. |
| `authors` | One or more author ids. Each id is the filename in `authors/` without `.md`. |
| `tags` | Lowercase hyphen ids. Reuse a tag from the list below before adding a new one. |
| `draft` | `false` for a finished post. `true` hides it from the published list in `README.md`. |
| `category` | One or more of `software`, `service`, `procurement`. |
| `showOn` | One or more of `industry-insights`, `product-updates`, `cost-estimation-series`, `customer-case-studies`. Use `industry-insights` unless the post is a product announcement, part of the cost series, or a customer story. |
| `bannerImage` | Card image. Path is `../images/posts/<file>`, and that file must exist. |
| `bannerImageAlt` | Short description of the card image. |
| `postBannerImage` | Image at the top of the article. Usually the same file as `bannerImage`. |
| `postBannerImageAlt` | Short description of that image. |

Image paths are relative to `posts/`. Use `../images/posts/...`. Do not use `/blog/images/...` or `https://quotr.ai/blog/images/...`. Inline images in the article body use the same relative path: `![alt](../images/posts/<file>)`.

The filename of the post is kebab-case, for example `12-construction-estimating-mistakes-to-avoid-in-2026-quotr-ai.md`.

### Optional fields

Add these only when the post needs them. Keep them when you edit a post that already has them.

| Field | What to write |
| --- | --- |
| `updatedDate` | Revision time, same format as `pubDate`. |
| `shareImage` | Social image. Usually the same path as `bannerImage`. |
| `llmsTxt` | One plain-language summary line, often a markdown link plus a clause. |
| `schemaJsonLd` | Schema.org JSON for the published page. Keep `https://quotr.ai/...` page URLs here. Image URLs inside it still use `../images/posts/...`. |
| `series` | Series name, when the post belongs to one. |
| `seriesOrder` | Positive integer position in that series. |

## Author file

`authors` in a post must match an existing file. To add a person, create `authors/<id>.md`. The id is lowercase letters, numbers, and hyphens, and it matches the filename.

```yaml
---
id: "xian-li"
name: "Xian Li"
shortName: "Xian Li"
role: "Cost Estimator"
image: "../images/authors/xian-li.jpg"
linkedin: "https://www.linkedin.com/in/..."
---
```

`id` and `name` are required. `shortName`, `role`, `image`, `linkedin`, and `twitter` are optional. Use `quotr-ai` when the byline is the company rather than a person.

For an author photo, save a 128 × 128 JPEG at `images/authors/<id>.jpg` and set `image` in the author file to `../images/authors/<id>.jpg`. Reuse that author ID in each post, including coauthored posts. Check that the face is clear in a small circular preview.

## Tags in use

`ai-estimating`, `bidding`, `buyers-guide`, `company`, `companyandevents`, `companyresearch`, `concrete`, `construction-costs`, `contractors`, `cost-trend`, `developers`, `drywall-framing`, `electrical`, `estimating`, `estimating-services`, `estimating-software`, `flooring`, `framing`, `general-contractors`, `glazing`, `how-to`, `hvac`, `industry-events`, `masonry`, `material-costs`, `painting`, `plumbing`, `preconstruction`, `pro-forma`, `procurement`, `software`, `software-comparison`, `steel-rebar`, `subcontractors`, `takeoff`, `tariffs-escalation`.
