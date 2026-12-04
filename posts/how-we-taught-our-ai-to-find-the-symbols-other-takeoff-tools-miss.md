---
title: How We Taught Our AI to Find the Symbols Other Takeoff Tools Miss
description: Quotr's own research proves why AI misses tiny symbols on construction
  drawings and when zooming in is safe. Tested in about 187,000 model requests across
  12 vision-language models, as Quotr's research page reports. Here's what it means
  for your takeoff.
slug: how-quotr-ai-finds-small-blueprint-symbols
pubDate: 2026-11-04T15:19:00-08:00
updatedDate: 2026-12-03T00:00:00.000Z
authors:
  - junzhe-shi
tags:
  - buyers-guide
draft: false
showOn:
  - industry-insights
bannerImage: ../images/posts/how-quotr-ai-finds-small-blueprint-symbols.jpg
bannerImageAlt: Floor plan with an orange grid, blue dots on detected symbols, and a close-up of an E-12 duplex receptacle
postBannerImage: ../images/posts/how-quotr-ai-finds-small-blueprint-symbols.jpg
postBannerImageAlt: Floor plan with an orange grid, blue dots on detected symbols, and a close-up of an E-12 duplex receptacle
shareImage: ../images/posts/how-quotr-ai-finds-small-blueprint-symbols.jpg
schemaJsonLd: >-
  {"@context":"https://schema.org","@graph":[
   {"@type":"BlogPosting","@id":"https://quotr.ai/blog/how-quotr-ai-finds-small-blueprint-symbols/#article","headline":"How We Taught Our AI to Find the Symbols Other Takeoff Tools Miss","description":"Quotr's published research (arXiv:2610.09313) on why vision models miss tiny symbols on construction drawings, when zooming in is provably safe, and what it means for takeoff. Quotr's research page reports about 187,000 model requests across 12 vision-language models.","image":"../images/posts/how-quotr-ai-finds-small-blueprint-symbols.jpg","author":{"@type":"Person","name":"Junzhe Shi","jobTitle":"Chief Technology Officer","worksFor":{"@type":"Organization","name":"Quotr.ai","url":"https://quotr.ai/"}},"citation":"arXiv:2610.09313","publisher":{"@type":"Organization","name":"Quotr.ai","logo":{"@type":"ImageObject","url":"https://quotr.ai/logo.svg"}},"datePublished":"2026-11-04","dateModified":"2026-12-03","mainEntityOfPage":{"@type":"WebPage","@id":"https://quotr.ai/blog/how-quotr-ai-finds-small-blueprint-symbols/"}},
   {"@type":"FAQPage","@id":"https://quotr.ai/blog/how-quotr-ai-finds-small-blueprint-symbols/#faq","mainEntity":[
    {"@type":"Question","name":"Why do AI tools miss small symbols on construction drawings?","acceptedAnswer":{"@type":"Answer","text":"A vision model splits an image into a fixed budget of visual tokens, and on a full-size sheet a small symbol can land on less than one token, too little to recognize reliably. In Quotr's benchmark a legend symbol spanned about 0.40 tokens per side on the whole sheet, and doubling the token budget on a whole sheet raises how large a symbol appears to the model by at most 41%."}},
    {"@type":"Question","name":"Does zooming in fix it?","acceptedAnswer":{"@type":"Answer","text":"Yes, when done correctly. Quotr's research proves that reading a sheet in overlapping close-up views, where no view is more zoomed-out than the whole sheet and neighboring views overlap by at least one symbol, cannot lower recall on average and usually raises it. On 34 construction-drawing test images, Quotr's research reports that its theory-guided views raised Gemini 3.8's mean recall from 62% to 90%."}},
    {"@type":"Question","name":"How was this tested?","acceptedAnswer":{"@type":"Answer","text":"In about 187,000 model requests across 12 vision-language models, as Quotr's research page reports."}},
    {"@type":"Question","name":"How does this connect to Quotr's software?","acceptedAnswer":{"@type":"Answer","text":"Quotr's research describes a safe-zoom method of overlapping closer views that raises recall on small blueprint symbols, and in the software line items link to editable markups on the drawing. The estimator reviews and owns the final count."}},
    {"@type":"Question","name":"Is the research public?","acceptedAnswer":{"@type":"Answer","text":"Yes. The paper is on arXiv (2610.09313) and the code and data are on GitHub, so anyone can check the results."}}
   ]}
  ]}
---
Authors: [Junzhe Shi, PhD](../authors/junzhe-shi.md)

Co-authored research with Yuan Gan, Quotr's Head of AI, and Shida Jiang

## Short answer
 
A takeoff sheet is a huge image covered in tiny marks, and when you feed the whole sheet to an AI at once, the small symbols can land on less than a single visual token, too little for any model to reliably see. We spent a paper's worth of work proving exactly when that happens and exactly when zooming in fixes it without introducing new errors. The result is a rule: read the sheet in overlapping close-up views that never zoom out relative to the full sheet. On 34 construction-drawing test images, Quotr's research reports that its theory-guided views raised Gemini 3.8's mean recall from 62% to 90%. That is the difference between a takeoff that misses a legend symbol and one that doesn't.
 
We published the whole thing, code and data included, because we think a claim about accuracy should be something you can check.
 
***
 
## Why "just read the whole drawing" doesn't work
 
If you have ever handed a 36-by-48 sheet to someone and asked them to count every receptacle symbol, you know the problem. The symbols are small, there are a lot of them, and they hide in legends, details, and dense plan areas. Your eyes solve this by zooming in, scanning a section at a time, and keeping track of where you've been.
 
An AI vision model doesn't get to do that by default. When you send it an image, the model doesn't see pixels the way you do. It breaks the image into a budget of "visual tokens," and everything on the sheet has to share that budget. On a full construction sheet, a legend symbol might get a fraction of one token. In our benchmark, a real legend symbol sent on the whole sheet spanned about 0.40 tokens per side. You cannot reliably recognize something you've only half-sampled, and neither can the model.
 
The obvious fix is "give it more resolution." We measured how much that actually buys you, and the answer is humbling: doubling the token budget on a whole sheet raises how large a symbol appears to the model by at most 41%. So a symbol at 0.40 tokens per side stays well under one token per side. Still too small. You can keep throwing pixels at the full sheet and you will keep hitting a wall, because the math of fitting a large image into a fixed token budget is working against you.
 
This is not a quirk of one model or one vendor. It is a property of how large images get fed to vision-language models in the first place. That mattered to us, because our customers' accuracy can't depend on waiting for the next, bigger model to come along.
 
## What we actually proved
 
The paper asks three questions: what limits these models on small objects, which of those limits a better model can remove, and whether the old approach of breaking an image into pieces still has a future. We answer them with a theory grounded in two simple quantities. One is how many visual tokens land across an object's side. The other is how much content a single look has to cover. Push the first one up and recognition improves. Let the second one balloon and the model has too much to account for in one pass.
 
From there, a clean result falls out. Breaking a sheet into overlapping views cannot, on average, lower how many symbols you find, as long as two conditions hold: no view is more zoomed-out than the whole sheet, and neighboring views overlap by at least one symbol so nothing falls in a crack. Both halves matter. Drop the overlap and you lose symbols on the seams. Zoom out and you are back to the original problem. Keep both and you are strictly better off, or at worst no worse. The paper also gives an executable rule with an explicit cost bound, and a released planning tool calculates the views and token requirements before the first model call.
 
In plainer terms: there is a right way to zoom in, we found it, and we proved it is safe.
 
## We tested it about 187,000 times
 
A proof is only worth so much if it falls apart on real drawings, so we ran the theory hard. About 187,000 model requests across 12 vision-language models, as Quotr's research page reports.
 
On controlled images, we tested the theory's predictions about which setups would beat which. Quotr's paper reports that 24 of its 40 predicted orderings held significantly and none was violated. When we checked the predictions after the fact in our other experiments, most held up as statistically significant and only a few failed; Quotr's paper reports that all 4 violations it found were OpenAI models sent larger images than its standard input. The pattern held.
 
The result we care about most is the one on construction drawings. On 34 construction-drawing test images, Quotr's research reports that theory-guided views raised mean recall for each of the five models compared, for example Gemini 3.8 from 62% to 90%. For a trade doing an electrical or plumbing takeoff, where a missed symbol is a missed count and a missed count is a wrong bid, that is the whole game.
 
## The solution: what this means for a takeoff
 
Research is only useful if it changes how plans are read, so here is what the safe-zoom rule means for a takeoff.
 
**Closer reading, done safely.** Instead of sending a full drawing to a model and hoping the symbols survive the shrink, read it in overlapping close-up views: Quotr's research (arXiv 2610.09313) shows that views that never zoom out, sized so symbols get enough visual tokens and overlapped so nothing is lost on the seams, raise recall on small symbols without giving it back.
 
**Closer reading finds the marks a single pass skips.** The whole reason the method exists is the small stuff: legend symbols, receptacles, diffusers, cleanouts, the dense callouts in a detail. On 34 construction-drawing test images, Quotr's research reports that its theory-guided views raised Gemini 3.8's mean recall from 62% to 90%. On a real sheet, those are counts a single full-sheet pass can miss, and a missed count turns into a short bid.
 
**It shows its work.** Every extracted quantity stays editable, and line items link to editable markups on the drawing. You scan the markups, confirm what's right, fix what isn't, and the count is yours. The AI does the slow, complete first read; you do the judgment.
 
**The method still matters as models improve.** It is about how the image is read, not which model reads it, and Quotr's paper argues that better models need fewer visual tokens per symbol, but a sheet can be arbitrarily large while a call's budget is fixed, so splitting does not become obsolete.
 
That is the solution in one line: a proven rule for reading plans that finds more, with every quantity left editable for your review.
 
## Why this makes us confident in Quotr
 
We didn't do this research to publish a paper. We did it because our software reads your plans, and we wanted to know, provably, what reading them the right way requires.
 
Most AI takeoff tools send a drawing to a model and hope the model is good enough. We did the opposite. We measured exactly where a full-sheet pass fails and worked out the conditions under which closer reading is guaranteed not to hurt.
 
Confidence, for us, isn't a slogan on a pricing page. It is a result we published with the code and data attached, so you don't have to take our word for any of it.
 
## The honest caveats
 
A good result deserves honest edges. The safe-zoom guarantee is about not making recall worse on average and raising it where it was leaving symbols behind; it is not a promise of perfect recall, and no method delivers that. Reading a sheet in more views costs more compute than a single pass, which is a tradeoff worth making in favor of finding more symbols. And in the paper's other experiments on messier images, 4 predicted orderings were violated; we reported them rather than hiding them, because that is what publishing code and data is for. The paper, the code, and the benchmark are all public so anyone can check our work.
 
## Read the research
 
The full paper is on arXiv, and the code and data are on GitHub.
 
- Paper: [Why VLMs Miss Small Objects, and When Zooming In Is Safe](https://arxiv.org/abs/2610.09313) (arXiv:2610.09313)
- Code and data: [github.com/shijunzhe/vlm-small-objects](https://github.com/shijunzhe/vlm-small-objects)
- More of our work: [Quotr Research](https://quotr.ai/research)
### Citation
 
Junzhe Shi, Yuan Gan, and Shida Jiang. "Why VLMs Miss Small Objects, and When Zooming In Is Safe." arXiv preprint arXiv:2610.09313 [cs.CV], 2026. Available at [https://arxiv.org/abs/2610.09313](https://arxiv.org/abs/2610.09313).
 
```bibtex
@article{shi2026vlmsmallobjects,
  title   = {Why VLMs Miss Small Objects, and When Zooming In Is Safe},
  author  = {Shi, Junzhe and Gan, Yuan and Jiang, Shida},
  journal = {arXiv preprint arXiv:2610.09313},
  year    = {2026},
  eprint  = {2610.09313},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url     = {https://arxiv.org/abs/2610.09313}
}
```
 
## FAQ
 
**Why do AI tools miss small symbols on construction drawings?**
Because a vision model splits an image into a fixed budget of visual tokens, and on a full-size sheet a small symbol can land on less than one token, too little to recognize reliably. In our benchmark a legend symbol spanned about 0.40 tokens per side on the whole sheet. Sending higher resolution helps only a little: doubling the token budget on a whole sheet raises how large a symbol appears to the model by at most 41%.
 
**Does zooming in fix it?**
Yes, if it's done correctly. Our research proves that reading a sheet in overlapping close-up views, where no view is more zoomed-out than the whole sheet and neighboring views overlap by at least one symbol, cannot lower how many symbols you find on average and usually raises it. On 34 construction-drawing test images, Quotr's research reports that its theory-guided views raised Gemini 3.8's mean recall from 62% to 90%.
 
**How was this tested?**
In about 187,000 model requests across 12 vision-language models, as Quotr's research page reports.
 
**How does this connect to Quotr's software?**
Quotr's research describes a safe-zoom method of overlapping closer views that raises recall on small blueprint symbols, and in the software line items link to editable markups on the drawing. You review and own the final count.
 
**Is the research public?**
Yes. The paper is on arXiv (2610.09313) and the code and data are on GitHub, so anyone can check the results.
 
## See it on your own plans
 
The fastest way to see what Quotr does with a takeoff is to run it on a sheet you know. [Start a free trial](https://quotr.ai/sign-up) or [book a 30-minute demo](https://quotr.ai/book-demo) and bring your densest drawing.
 
***
 
## About Quotr.ai
 
Quotr.ai is an AI-powered construction estimation, takeoff and procurement platform built for contractors, subcontractors, and developers. Quotr.ai says it is currently backed by Llama Ventures and based in the San Francisco Bay Area. Learn more at [quotr.ai](https://quotr.ai/). The platform has three parts: **Quotr Software** (AI takeoff, estimating, and bidding, including the AI agent that reads your plans), **Quotr Service** (done-for-you cost estimates, takeoffs, and pro formas), and **Quotr Procurement** (which Quotr.ai says is its factory-direct material sourcing program for windows, doors, cabinetry, flooring and bath, with door-to-door delivery).
