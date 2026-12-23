Even if you’ve been working in a profession for a long time, you can still learn new things. Recently, I learned that you can use a browser testing tool like Playwright to catch bugs that are actually CSS styling bugs which are not purely functional.

I have been writing some tests for an educational app. On one part of the app, there is a set of tile elements for classes. Each one has a class number, a teacher assigned to the class and a class name. Names are generally something like “Mrs Smith Grade 4” or “Chen 6/7”, which are short and direct. When a class is created, the user (likely a teacher) can give the class whatever name they want. 

The class name element in the UI has some CSS styling like this:

```CSS
.labelName {
    font-size: 17px;
    padding: 0 10px;
    max-height: 50px;
    overflow: hidden;
  }
```

A bug was found recently where the overflow: hidden attribute was removed accidentally, and if a class name was long, like “This is Mr Grant’s Grade 1 Class But Sometimes It’s Taught By Ms Gray And It Might Have Some Grade 2’s Sometimes”, the text would overflow the tile and look messy. Obviously this is a clear bug, but also it’s not a functional one. The app works fine even if the text is “too long”.

When I started writing Playwright tests for this feature, I initially thought that verifying that such styling issues couldn’t be caught by Playwright or Selenium or any other DOM-based test automation tool, and would require visual testing tools. Surely Playwright couldn’t detect when text is styled incorrectly?

It turns out I was incorrect. This case can be handled by Playwright (and likely Selenium WebDriver, but I cannot confirm that).

The key thing I didn’t understand was that Playwright could find element attributes such as size and position of an element and compare how an element inside of another element is sized. If an inner element is sized “too big” compared to the outer element that contains it. 

Every element in the DOM of a web page has a length and width as well as a position. Here we’re interested in the length and width of two elements that might look like this:

```HTML
<div class=”classroom-tile”
    <div class="labelTitle">
      <!-- not really important -->
    <\div>
      <div class="labelName">
        Class Name Here
      </div>
 </div>
```

The _.labelName_ element is located within the .classroom-tile element along with another element called _.labelName_ element. Each of these elements have a size and we can see that _.labelName_ is an inner element of .classroom-tile.

Because Playwright can evaluate browser JavaScript, we can compare these element sizes using code like this 

```javascript
import { expect, type Locator } from '@playwright/test';

type Rect = { left: number; top: number; right: number; bottom: number };
type Clip = Rect & { clipsX: boolean; clipsY: boolean };

export async function textFitsInside(inner: Locator, outer: Locator, tolerance = 1): Promise<boolean> {
  const card = outer.first();
  const cardBox = await card.boundingBox();
  if (!cardBox) throw new Error('Outer element is not rendered.');

  // Read the raw measurements from the page in one round trip.
  const { rects, clips } = await inner.first().evaluate((el, cardEl) => {
    const range = document.createRange();
    range.selectNodeContents(el);
    const rects = Array.from(range.getClientRects())
      .filter(r => r.width > 0 && r.height > 0)
      .map(r => ({ left: r.left, top: r.top, right: r.right, bottom: r.bottom }));

    // The padding box of every parent between `el` and the card that clips its overflow.
    const clips = [];
    for (let node: Element | null = el; node && node !== cardEl; node = node.parentElement) {
      if (node === document.body || node === document.documentElement) break;
      const style = getComputedStyle(node);
      const clipsX = style.overflowX !== 'visible';
      const clipsY = style.overflowY !== 'visible';
      if (!clipsX && !clipsY) continue;
      const box = node.getBoundingClientRect();
      const left = box.left + node.clientLeft;
      const top = box.top + node.clientTop;
      clips.push({ left, top, right: left + node.clientWidth, bottom: top + node.clientHeight, clipsX, clipsY });
    }
    return { rects, clips };
  }, await card.elementHandle());

  // Trim each rectangle to what the clipping parents let through.
  const visible = rects
    .map(r => (clips as Clip[]).reduce((acc: Rect, c) => ({
      left: c.clipsX ? Math.max(acc.left, c.left) : acc.left,
      right: c.clipsX ? Math.min(acc.right, c.right) : acc.right,
      top: c.clipsY ? Math.max(acc.top, c.top) : acc.top,
      bottom: c.clipsY ? Math.min(acc.bottom, c.bottom) : acc.bottom,
    }), r))
    .filter(r => r.right > r.left && r.bottom > r.top);

  if (visible.length === 0) throw new Error('Inner element shows no text.');

  return visible.every(r =>
    r.left >= cardBox.x - tolerance &&
    r.top >= cardBox.y - tolerance &&
    r.right <= cardBox.x + cardBox.width + tolerance &&
    r.bottom <= cardBox.y + cardBox.height + tolerance
  );
}
```

The gist of the above is that the outer and inner elements sizes are calculated within a tolerance, and then each dimension is calculated. If the inner element has a longer length than the outer element or a wider width than the outer element, the check fails. Otherwise, the inner element is within the tolerance of the outer element and the check passes. Pretty cool.

This just goes to show that sometimes you can teach an old dog - or SDET - new tricks. 

