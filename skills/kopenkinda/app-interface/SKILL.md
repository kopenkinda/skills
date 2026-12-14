---
name: app-interface
description: Clean, modern design for product UI people work in every day - dashboards, admin panels, tables, forms, settings, detail views and internal tools. Use when building, restyling, prototyping or reviewing app screens. Not for landing pages or marketing sites.
---

# App interface

People open an app to get work done, many times a day. Aim for the finish of a well-made product dashboard: calm, clearly organised, every edge deliberate. The screen should look designed, not assembled from what was left after removing things.

## 1. Start from the design system

- Before designing, find the project's design system: its component library, tokens, any design guide (`design.md`, a UI kit route, Storybook) and its best existing screens.
- Build from its components, variants and sizes. Density, control and tap-target size, radius and type come from there, including the right size for the device, such as a touch till versus a back-office screen. Change a component through its variants, not one-off classes.
- When the screen needs a pattern the system lacks (a panel header row, a row of numbers, a touch-sized list row), build it once as a local component instead of repeating markup, and name it in the hand-off as a candidate for the design system with the variant or size it would need. Don't add it to the shared library unasked.
- With no design system, define a small set of tokens first (spacing, radius, type sizes, surfaces) and use only those.

The rest of this skill fills the gaps the design system leaves. Where it has decided something, it wins.

## 2. Ground the screen

Before any layout, write one line each: who opens this screen, how often, and the first question they want answered. That question gets the most visual weight. Everything else supports it.

## 3. Plan, then check the plan

Sketch the screen as an ASCII wireframe before writing code:

- The 2-4 regions a person thinks of separately (for example today's sales, the period analysis, the store's details), where each sits and how wide it is.
- What each region contains and which design-system components it uses.
- The one element that gets the most weight.

Then check the plan against the generated-dashboard defaults below and revise anything that drifted into one:

- The card kit: every item in its own card, cards inside cards, a card around a lone control or number.
- A row of KPI tiles with icons in tinted squares.
- The broadsheet: everything on one flat plane, held together only by hairlines and dense columns.
- Eyebrows: a small all-caps or muted label above a title.

## 4. Regions are panels

- One panel per region, using the project's card or panel component. Never a panel inside a panel. Never a panel for a single value, control or button row.
- Every panel has the same anatomy: the same inner padding, and a header row with the title on the left and the region's own controls (period picker, toggle, action) on the right, vertically centred. Content starts at the same inset as the title.
- Panels on one row share their top and bottom edges. The gap between panels is one value, the same horizontally and vertically.
- A side column holds secondary regions (details, actions, hours). Balance it against the main column so neither runs far past the other.
- The page header (title, status, primary action) sits on the page, not in a panel.
- These rules cover every panel on the screen, including ones built from existing components. An existing panel placed as-is keeps its old header, labels and charts, and the screen ends up mixing two styles. Restyle it to match, or rebuild it from its data.

## 5. Lines

- A divider runs the full width or height of its container, edge to edge, or it isn't there. No line that stops in mid-air or starts at the padding on one side and the edge on the other. Build split columns with dividers between cells that carry their own padding, not with borders on padded children.
- A row of numbers inside a panel is either a full-width strip whose dividers touch the panel's edges, or separated by spacing alone. No short vertical lines between items in a row.
- Inside a panel, prefer spacing to lines. Use lines for table rows, for a full-width break under the panel header, and between equal columns such as a row of numbers.
- Don't outline anything that already sits on a panel surface.

## 6. Type and numbers

- Four sizes per screen at most: page title, panel title, body, and one large size for the key numbers. Use weight and the muted tone for the rest.
- Secondary text is one muted tone, not several shades of gray.
- Body text 14px. Keep tight row heights for tables of records; everything else gets comfortable spacing.
- Numbers: `font-variant-numeric: tabular-nums`, right-aligned in tables, consistent precision, units in the header instead of every cell.
- Truncate long text with an ellipsis and the full value on hover. Layout never breaks on a long name, an empty field or a huge count.

## 7. Charts

- A chart earns its place by showing a shape: several points over time or across categories. For one or two values, show the numbers instead.
- Give a chart real height (at least about 200px), muted axis labels, faint gridlines, and the same series colours everywhere on the screen. Put the legend in the panel's header row.

## 8. Emphasis

- Build hierarchy with size, weight and position. Use color for meaning, not rank.
- One accent color, spent on the primary action and the current selection. Status colors appear only where they carry status.
- One primary button per view. Other actions are secondary or live in a menu.
- Icons only where they speed recognition: a toolbar, a status, a known action.
- No badge or pill for values that are just text. Keep a pill for status the user filters or acts on.
- No greetings, emoji, decorative illustrations, or charts added to fill space.

## 9. Behavior

- Keep the user in place. Edit inline or in a side panel when the context matters. Reserve modals for focused decisions and destructive confirmations.
- Every view has an empty, loading and error state. Empty states say what goes here and offer the action that fills it. Loading keeps the layout's shape so nothing jumps when data arrives.
- Feedback lives where the action happened: the row updates, the button shows progress. Toast only for background results or undo.
- Destructive actions name the object ("Delete 3 invoices") and confirm or offer undo.
- Keyboard: visible focus, logical tab order, Enter submits, Escape closes.
- Motion is functional and short: 150-200ms for state changes, none for content that just appeared. Respect reduced motion.

## 10. Critique from a screenshot

Take a screenshot at real size and check it:

- A line that ends in mid-air or doesn't reach both ends of its container.
- Panels with different padding, title size, header layout or radius, often the ones reused from existing code.
- A row of panels with ragged bottoms, or one column running far past its neighbour.
- A region that is crammed, or mostly empty.
- Whether it would look at home next to the app's best existing screens.

Fix what you find and take another screenshot. Then remove one thing that doesn't earn its place.
