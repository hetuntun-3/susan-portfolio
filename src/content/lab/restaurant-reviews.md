---
title: "Does a \"good value\" label change what diners say?"
kind: lab
status: published
statusNote: Columbia class project · team of 6
date: 2026-12-09
skills: [Excel, LLMs, Review coding]
summary: A team study of Google reviews for French restaurants that a dining guide marks as good value. My part was the human check that told us whether the LLM's review scores could be trusted.
---

## The question

When a guide calls a restaurant good value, do diners start judging it more kindly because of the label? Or does the guide simply pick places diners already liked?

## How we approached it

1. **Same price, side by side.** We compared labeled restaurants with similar ones at the same price.
2. **Before and after.** We followed restaurants for two years before and after they gained or lost the label, against restaurants that kept it all along.
3. **Scoring at scale.** An LLM read each review and scored the overall sentiment, the sentiment on 12 attributes (food, service, price, ambience and more), and whether the diner said what they had expected.

## My part: checking the LLM

An LLM can score thousands of reviews, but the scores only matter if they match what a careful reader would say. I coded reviews by hand in the team's coding workbook, using the same 12 attributes and five sentiment labels, so the two could be compared.

- **Blind.** Coders saw only the review text: no restaurant name, no award, no star rating.
- **One attribute at a time.** Each attribute was judged only from the sentences about it, so a glowing review didn't make every attribute glow.
- **Mention needs evidence.** Naming a dish or the size of the party didn't count as talking about it.
