# Investigation Report: Issue #318 - Lost Styles (background-image) in Shadow DOM

## Issue Summary
Background-image styles are not properly captured when elements are inside a shadow root. This causes the captured DOM snapshot to lose these styles, resulting in missing visual elements.

## Root Cause Analysis

### The Problem
The bug occurs due to a **structural mismatch** between the original DOM tree and the cloned DOM tree when processing shadow DOM elements with background images.

### How Shadow DOM is Cloned (src/core/clone.js:258-298)

When an element has a `shadowRoot`, the cloning process:

1. **Line 278**: Extracts CSS from the shadow root
   ```javascript
   const rawCSS = extractShadowCSS(node.shadowRoot)
   ```

2. **Line 279**: Rewrites shadow-specific selectors (`:host`, `::slotted`) for flat DOM
   ```javascript
   const rewritten = rewriteShadowCSS(rawCSS, scopeSelector)
   ```

3. **Line 282**: **Injects a `<style>` tag as the FIRST CHILD** of the clone
   ```javascript
   injectScopedStyle(clone, seed + rewritten, scopeId)
   ```

   This is defined in `src/utils/clone.helpers.js:151-158`:
   ```javascript
   export function injectScopedStyle(hostClone, cssText, scopeId) {
     if (!cssText) return
     const style = document.createElement('style')
     style.setAttribute('data-sd', scopeId)  // ← Marker attribute
     style.textContent = cssText
     hostClone.insertBefore(style, hostClone.firstChild || null)  // ← PREPENDED
   }
   ```

4. **Lines 296-298**: Clones all shadow DOM children and appends them as regular children
   ```javascript
   const cloneList = await idleCallback(Array.from(node.shadowRoot.childNodes), callback, options.fast)
   shadowFrag.append(...cloneList.filter(clonedChild => !!clonedChild))
   clone.appendChild(shadowFrag)
   ```

### DOM Structure Transformation

**BEFORE (Original DOM):**
```
<custom-element>
  └─ .children[0]: <div>Light DOM child</div>
  └─ .shadowRoot
      └─ <div style="background-image: url(...)">Shadow content</div>
```

**AFTER (Cloned DOM):**
```
<custom-element data-sd="s1">
  └─ .children[0]: <style data-sd="s1">/* scoped CSS */</style>  ← INJECTED!
  └─ .children[1]: <div>Light DOM child</div>
  └─ .children[2]: <div style="background-image: url(...)">Shadow content</div>
```

### The Bug in Background Image Processing (src/modules/background.js:134-139)

After cloning completes, `captureDOM()` calls `inlineBackgroundImages()` to convert all `url(...)` references to data URLs (src/core/capture.js:109):

```javascript
await inlineBackgroundImages(state.element, state.clone, state.styleCache, state.options)
```

The `inlineBackgroundImages()` function uses **index-based parallel traversal**:

```javascript
// Line 134-139 in src/modules/background.js
const sChildren = Array.from(srcNode.children)
const cChildren = Array.from(cloneNode.children)
  .filter(el => !(el.dataset && el.dataset.snapdomPseudo))  // Only filters pseudo-elements!
for (let i = 0; i < Math.min(sChildren.length, cChildren.length); i++) {
  queue.push([sChildren[i], cChildren[i]])
}
```

**The filter only removes `data-snapdom-pseudo` elements (for ::before/::after), NOT `data-sd` shadow DOM styles!**

### Why It Fails

Using the example above:

```javascript
// Original DOM
sChildren = [
  0: <div>Light DOM child</div>
]
// Length: 1

// Cloned DOM
cChildren = [
  0: <style data-sd="s1">...</style>,           // ← Injected shadow style
  1: <div>Light DOM child</div>,
  2: <div style="background-image: ...">...</div>  // ← Shadow content
]
// Length: 3

// Iteration
for (i = 0; i < Math.min(1, 3); i++) {
  // i=0: pairs sChildren[0] with cChildren[0]
  //      pairs <div>Light DOM</div> with <style>!!!
}

// Result: Shadow content at cChildren[2] is NEVER processed!
// Its background-image URL never gets inlined to a data URL!
```

### Code Flow Summary

1. **src/core/clone.js** (deepClone)
   - Detects shadow root
   - Injects `<style data-sd="...">` as **first child**
   - Appends shadow content as regular children
   - Shadow DOM structure is flattened

2. **src/core/capture.js** (captureDOM)
   - Line 109: Calls `inlineBackgroundImages(original, clone)`

3. **src/modules/background.js** (inlineBackgroundImages)
   - Lines 134-139: Walks children using **parallel index-based matching**
   - Assumes `srcNode.children[i]` matches `cloneNode.children[i]`
   - **WRONG ASSUMPTION**: Clone has extra injected `<style>` tags
   - Shadow DOM elements get misaligned and skipped

## Impact

- Any custom element using shadow DOM with `background-image` will lose those images in snapshots
- Affects `background-image`, `mask`, `mask-image`, and `border-image` properties (all processed by `inlineBackgroundImages()`)
- External URLs remain as-is instead of being converted to data URLs
- Results in broken/missing visuals in the captured snapshot

## Potential Solutions

### Solution 1: Filter Shadow DOM Style Tags (Simple Fix)
Modify `src/modules/background.js:136` to also filter out shadow DOM style injections:

```javascript
const cChildren = Array.from(cloneNode.children)
  .filter(el => !(el.dataset && (el.dataset.snapdomPseudo || el.dataset.sd)))
```

**Pros:**
- Minimal code change
- Maintains parallel traversal performance
- Consistent with existing pseudo-element filtering

**Cons:**
- Relies on structural assumptions
- Fragile if other elements get injected later

### Solution 2: Use Element Matching Instead of Indices
Replace index-based pairing with tag-based or attribute-based matching:

```javascript
for (const sChild of sChildren) {
  // Find corresponding clone by matching tagName, id, classes, etc.
  const cChild = findMatchingClone(sChild, cChildren)
  if (cChild) queue.push([sChild, cChild])
}
```

**Pros:**
- More robust to structural differences
- Handles any number of injected elements

**Cons:**
- More complex implementation
- Potentially slower for large DOMs
- May have edge cases with duplicate elements

### Solution 3: Inline Background Images During Clone Phase
Move background image processing into `deepClone()` before the structure changes:

**Pros:**
- Processes elements while shadow DOM structure is still intact
- Eliminates structural mismatch entirely

**Cons:**
- Requires refactoring
- Changes the order of operations
- May impact performance timing

## Recommended Fix

**Solution 1** is the best immediate fix because:
- It's a one-line change that directly addresses the root cause
- Maintains existing architecture and performance
- Aligns with the existing pattern for filtering injected elements
- Low risk of introducing regressions

## Testing Strategy

1. Create test with custom element containing shadow DOM
2. Add inline `background-image` style to shadow content
3. Capture with snapdom
4. Verify the background-image URL is converted to data URL in the clone
5. Check that the element exists and has the background property set

## Files to Modify

- **src/modules/background.js:136** - Add `data-sd` to filter condition

## References

- Issue: https://github.com/zumerlab/snapdom/issues/318
- StackBlitz Demo: (provided in issue)
- Affected Code:
  - src/modules/background.js:134-139
  - src/core/clone.js:258-299
  - src/utils/clone.helpers.js:151-158
  - src/core/capture.js:109
