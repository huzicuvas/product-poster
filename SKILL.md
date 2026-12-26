---
name: product-poster
description: Turn a product photo into a premium 4:5 poster ad in one go. Use when the user mentions product-poster, asks for a poster for a product, or sends a product image and wants a poster ad. Takes the product image, keeps the product itself unchanged, and builds a classy poster around it with a short headline, a few spec chips, and one price or CTA line.
license: MIT
author: Huzaifa Imran (github.com/huzicuvas)
version: 1.1.0
---

# Product Poster

One product image in, one premium poster out. The product itself is never
redesigned — the poster is built around it.

## Trigger

Use this skill when the user:
- mentions `product-poster`, or says "make a poster" / "poster for this product"
- sends a product image and asks for a poster ad

## Inputs (ask only for what's missing)

1. **Product image** (required) — a clear photo or cutout of the product.
   If the user only names a product, ask for the image before generating.
2. **Product name** — as it must appear on the poster, spelled exactly.
3. **Headline or offer** — one line. If the user gives none, write one from
   the product's real selling point. Never invent a discount, price, or claim.
4. **Palette** (optional) — if the user gives brand colors, use them. If not,
   pull the palette from the product itself.
5. **Size** — default 4:5 (Instagram/Facebook poster). Alternatives: 1:1
   square, 9:16 story. Ask only if the user needs something else.

## The master prompt

Fill the brackets, then generate with the product image as the reference:

```
Turn the supplied product image into a finished [4:5] poster ad.
Preserve the product exactly: same shape, same colors, same logo, same
details. Do not redesign it, do not add a second product, do not change
its proportions.

Place the product large and centered, floating on a premium background
drawn from the product's own colors: deep [color] with a soft radial glow
behind the product and generous empty space around it.

Text on the poster, in this order:
- Headline, huge and heavy: "[headline]" — [serif display / heavy condensed
  sans, pick one], in [cream / white].
- Two or three short spec chips in small caps: "[chip 1]" "[chip 2]" "[chip 3]".
- One line at the bottom: "[price or CTA]" — small, quiet, never louder
  than the headline.

Style: premium studio product ad, soft shadows under the product, subtle
grain, no clutter, no extra props, no fake badges, no invented logos.
```

## Art-direction rules (non-negotiable)

- **Palette comes from the product.** Never default to grey, blue gradients,
  or purple. One deep background color + one light text color + one accent
  taken from the product.
- **Product unchanged.** If the generation alters the product (wrong color,
  warped logo, extra parts), it failed — regenerate, don't ship it.
- **Text budget: ~10 words total on the poster.** AI image tools garble long
  text. Headline + 2–3 chips + one bottom line is the max. Short words,
  big type.
- **One idea per poster.** No second headline, no paragraph, no feature list.
- **No invented content.** No fake prices, discounts, testimonials, ratings,
  or "50% off" unless the user supplied them. The product name must be
  spelled exactly as given.
- **No AI-slop tells.** No purple-blue gradients, no generic sans everywhere,
  no centered wall of text, no meaningless geometric shapes.
- **Paid-ad standard:** the poster must look like a paid ad, not a
  template. If it looks generic, change the palette, the type, or the
  composition — don't just re-run the same prompt.

## Workflow

1. Read the product image. Note its real colors, shape, and any text/logo
   already on it.
2. Pick the palette from the product. Pick the headline (user's, or one real
   selling point).
3. Fill the master prompt and generate with the product image as reference.
   Append the guardrails block (above) to whichever prompt you use.
4. **Read the result back.** Check three things: (a) the product still looks
   like the product, (b) every word on the poster is spelled right,
   (c) nothing invented (price, badge, claim) snuck in.
5. If text is garbled or the product is wrong, fix the prompt (shorter text,
   simpler words) and regenerate once. If it fails twice, say so plainly and
   offer a text-light version (headline only, specs as caption text instead
   of on-poster text).
6. Deliver the poster file. Offer a variant (different headline, different
   background color, or 9:16 story size) only after the first one lands.

## Guardrails — keep it from looking AI

Append these lines to the master prompt:

```
Also: render every word on the poster exactly as written — no extra words,
no rewording, no misspellings. One soft directional shadow under the
product, matching a single light source. Subtle film grain over the whole
poster so flat colour reads like print, not a screen. Matte surfaces, not
glossy plastic. No glow halos, no lens flare, no floating light streaks.
No extra props, no extra products, no decorative shapes that don't mean
anything. If an element doesn't sell the product, it doesn't go on the
poster.
```

Garbled text and plastic-smooth gradients are the two things that scream AI on a poster. The grain line fixes the gradient; the text line fixes spelling; the shadow line fixes the floating-product look.
