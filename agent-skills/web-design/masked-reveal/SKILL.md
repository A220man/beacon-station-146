# masked-reveal

**Issue:** Words never appear because CSS `transform: translateY(110%)` conflicts with the GSAP tween. GSAP parses the existing CSS transform into a pixel `y` value, so after the tween the words still sit below the mask and the heading stays invisible.

**Fix:** Remove the CSS `transform` and set the start state only in JS.

## Before (broken)

```css
.word {
  transform: translateY(110%);
}
```

```js
gsap.fromTo(words, { yPercent: 110 }, { yPercent: 0, duration: 1 });
```

## After (fixed)

```js
gsap.set(words, { yPercent: 110 });
gsap.fromTo(words, { yPercent: 110 }, { yPercent: 0, duration: 1 });
```

Or simply:

```js
gsap.fromTo(words, { yPercent: 110 }, { yPercent: 0, duration: 1 });
```

When using `fromTo` alone, GSAP will set the starting state internally, but if the CSS `transform` is present it gets parsed into pixels and causes the conflict. Explicitly setting the start state with `gsap.set()` before the tween, or removing the CSS `transform` entirely, resolves the issue.

## Note on word splitting

Splitting on whitespace treats a whole Chinese or Japanese heading as one word. Use `Intl.Segmenter` for proper segmentation:

```js
const segmenter = new Intl.Segmenter(lang, { granularity: "sentence" });
// or "word" for word-level granularity
