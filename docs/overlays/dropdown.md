---
isIndex: false
title: Dropdown
description: A contextual menu positioned against its trigger, with a three-class transition contract.
weight: 5
icon: square-chevron-down
---

A contextual menu. Unlike [`.modal`](../modal/) and [`.drawer`](../drawer/), it is not a panel: it is positioned against its trigger, stays out of the top layer, and has a tighter JavaScript contract because it animates in both directions.

```html
<div class="dropdown">
  <button class="dropdown-toggle js-dropdown-toggle" aria-expanded="false">Label</button>
  <ul class="dropdown-menu">
    <li><a href="#">Item</a></li>
    <li><hr></li>
    <li><a href="#">Item</a></li>
  </ul>
</div>
```

## Three classes, three jobs

| Class | Role |
| --- | --- |
| `.dropdown` | The positioning context, `inline-flex` and `position: relative`, and the anchor of its menu |
| `.dropdown-toggle` | The trigger, styled: transparent, with a chevron on `::after` |
| `.dropdown-menu` | The menu panel, under the trigger (see [Staying on screen](#staying-on-screen)) |

The trigger needs **both** `.dropdown-toggle` for the styling and `.js-dropdown-toggle` for the script. They are separate on purpose, so a trigger can be a `.btn`, a [`.btn-share`](../../buttons/btn-share/) or a plain button and still be found by the same script.

**`.js-dropdown-toggle`'s next element sibling must be the `.dropdown-menu`.** That is how the script pairs the two; there is no `data-target` here.

## Items are styled by element, not by class

`.dropdown-menu` styles `li a` directly. There is no `.dropdown-item` rule in this package, and no `.dropdown-divider` rule either: a separator is a plain `<hr>` taking whatever [css-base](../../../css-base/base/) gives it. Adding those classes to your markup is harmless but changes nothing.

Links get `white-space: nowrap`, so the menu widens to its longest item rather than wrapping. `--dropdown-min-width` sets the floor.

## The chevron

Drawn on `::after` as a mask from `--dropdown-icon`, and rotated by the trigger's own ARIA state:

```css
&[aria-expanded="true"]::after { rotate: 180deg; }
```

So the arrow follows `aria-expanded` rather than a state class. If your script forgets to update the attribute, the menu opens with the chevron still pointing down, which makes the omission visible during development rather than only to screen reader users.

The trigger also lays a transparent `::before` over its whole positioning context, widening the click target beyond the text.

## The three-class transition contract

The script toggles three classes on the **menu**, in this sequence:

| Class | Meaning | Effect |
| --- | --- | --- |
| `.showing` | Opening transition has started | Visible and clickable, still at its closed opacity and offset |
| `.show` | Fully open | Opacity 1, translate 0 |
| `.hiding` | Closing transition has started | Still visible while it animates out |

```css
&.show, &.showing, &.hiding { pointer-events: auto; visibility: visible; }
&.show                      { opacity: 1; transform: translateY(0); }
```

The three exist so the menu can animate **out** before being removed from the flow. A single `.show` class would make the closing transition impossible: removing it would snap `visibility` to `hidden` on the same frame as the opacity change, and nothing would be seen.

The script must also keep `aria-expanded` on the toggle in sync with the state.

Transitions are inside `@media (prefers-reduced-motion: no-preference)`, so the three classes still work with motion disabled; they simply take effect instantly.

## Without JavaScript

With scripting disabled, nothing toggles `.show`, so under `@media (scripting: none)` the menu opens on `:hover` of the `.dropdown` and on keyboard focus inside it (`:has(:focus-visible)`) instead, and the chevron turns with it. The links stay reachable with a pointer and with the keyboard. Keyboard focus rather than `:focus-within`: a click leaves the focus on the toggle, and the menu would stay open after the pointer has gone.

Two more adjustments apply in that mode. The toggle's `::before` no longer covers the whole item, since the toggle opens nothing by itself: a link next to it stays clickable. And the menu waits 0.4s before closing, so the pointer can cross a gap between the item and its menu, as with a mega menu laid out below a header.

The rule never applies when a script runs, so it cannot fight the script's own state. It reaches the menu as a **direct child** of `.dropdown`, like the rest of the contract.

## Alignment

`.dropdown-menu-end` aligns the menu to the inline end of its trigger rather than the start. It is the only variant, and it goes on the menu, not on the container.

```html
<ul class="dropdown-menu dropdown-menu-end">...</ul>
```

## Staying on screen

Where the browser supports CSS anchor positioning (`anchor-scope` and `position-try-fallbacks`: Chrome 131, Firefox 147, Safari 26), the open menu is tied to its `.dropdown` and the browser keeps it on screen. When the side it is aligned on would run off an edge of the viewport, it opens from the other side of its trigger. When there is no room below, it opens above.

```css
.dropdown-menu:is(.showing, .show, .hiding):not(:where(.is-contained)) {
  position: fixed;
  position-anchor: --dropdown;
  position-area: block-end span-inline-end;
  position-try-fallbacks: flip-inline, flip-block, flip-block flip-inline;
}
```

A few choices follow from how the browser picks a position:

- **The open menu is fixed.** The browser only tries another position when the menu overflows its containing block. The `.dropdown` keeps `position: relative` for the toggle's `::before`, so an absolute menu would be measured against the dropdown, never against the screen. A fixed one is measured against the viewport, **unless an ancestor is the containing block of fixed boxes** (see [Inside a containing block](#inside-a-containing-block)). An animation that comes to rest should end on `translate: none`, not `0 0`.
- **Only an open menu is anchored.** A box keeps the position it last fitted until it overflows again. A menu anchored all the time would keep the side it took at an earlier scroll position, and could open above its trigger with room below it. Anchored at each opening, it starts again from its own side.
- **The block-axis flips are needed for the inline one.** A position that overflows at the bottom is rejected as a whole, so without `flip-block` a menu low in the viewport could not change sides either.
- **Each dropdown is its own anchor scope.** Every `.dropdown` names itself `--dropdown`, and `anchor-scope` keeps each menu on its own.

A rule that moves the menu with `inset-inline-*` should set `position-area` along with it. `.dropdown-menu-end` does: `block-end span-inline-start`, so its `inset-inline-end: 0` holds the menu on the trigger's end.

Without support, and with scripting off, the menu stays absolute under its trigger. Keeping it on screen is then the script's job, if it wants to. A script can tell the two cases apart from the computed `position` of the open menu: `absolute` means the browser does not place it.

### Inside a containing block

An ancestor with any of these becomes the containing block of the fixed menu, in place of the viewport:

- a `transform`, `translate`, `rotate`, `scale` or `perspective` other than `none`;
- a `filter` or `backdrop-filter` other than `none`;
- `contain: layout` or `paint`, which `strict` and `content` include;
- `will-change` on one of these properties.

`container-type` is not on the list: a container query does not make its container the containing block of fixed boxes (checked in Chromium, WebKit and Firefox).

The menu then turns at that ancestor's edges, and when the ancestor is a strip, such as a header with `contain: layout`, there is no room for it on either side: it is squeezed into the strip and rides up over its trigger.

`.is-contained` on the menu leaves it out of the anchored placement: it stays absolute under its trigger, as without support, and the script places it. The rule excludes it through `:where()`, so its specificity does not change. A script that sets the class should decide at each opening, since a media query can add or remove containment: a fixed box with `inset: 0` placed next to the menu covers its containing block, and one placed at the root covers the viewport.

## Inside a navigation

[`.nav`](../../navigation/nav/) restyles `.dropdown-toggle` to take the navigation's own text colour, so a dropdown in a header menu matches the links beside it without a variant class.

## It uses `z-index`, not the top layer

`.dropdown-menu` is positioned with `z-index: var(--dropdown-z-index)` inside its own stacking context. Unlike a panel, it can therefore be trapped under a sticky header, and, while it is absolute (no support, or `.is-contained`), clipped by an ancestor with `overflow: hidden`. A fixed menu escapes that clipping, unless the ancestor is also its containing block. If that happens, the fix is the ancestor's overflow, not a higher `z-index`.
