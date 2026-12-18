# Week 2 Assignment: Flexbox Practice – Moving Boxes Around the Screen

**Course:** Advanced Frontend Web Development
**Student:** YOUR NAME HERE *(replace before submitting)*
**Technologies:** HTML and CSS only – **no JavaScript**

| Link | URL |
|------|-----|
| 🎥 **Video demonstration** | `PASTE YOUR YOUTUBE (UNLISTED) OR GOOGLE DRIVE LINK HERE` |
| 🌐 **Live site (bonus, GitHub Pages)** | `https://YOUR-USERNAME.github.io/week2-flexbox-practice/` *(optional)* |

---

## 1. Project Overview

A full-screen flex container holds **6 coloured, numbered boxes**. A single CSS
`@keyframes` animation changes the container's Flexbox properties so the boxes
travel through **all 9 positions of the screen** (Top Left → Bottom Right) and
then show **extra column and wrap layouts**. The animation repeats forever.

Rules followed: Flexbox only for placement – no Grid, no `position: absolute`,
no margins for positioning, no JavaScript.

## 2. Project Structure

```
week2-flexbox-practice/
├── index.html        # the container and the 6 boxes
├── style.css         # Flexbox layout + @keyframes animation
├── README.md         # this documentation
└── screenshots/      # one screenshot per position / layout
```

## 3. How to Run

1. Download or clone the repository.
2. Open `index.html` in any browser.
3. Watch the boxes move. **Hover over the page to pause** the animation (useful for screenshots).

## 4. Flexbox Properties Used

| Property | Where | What it does |
|----------|-------|--------------|
| `display: flex` | `.container` | Turns the container into a flex container, so its children become flex items. |
| `width: 100%; height: 100vh` | `.container` | Makes the container fill the whole screen (100% of the viewport height). |
| `flex-direction` | `.container` + keyframes | Sets the **main axis**. `row` = left → right (default). `column` = top → bottom. |
| `justify-content` | `.container` + keyframes | Aligns the items along the **main axis** (horizontal in a row): `flex-start` = left, `center` = middle, `flex-end` = right. `space-between` / `space-around` spread the items out. |
| `align-items` | `.container` + keyframes | Aligns the items along the **cross axis** (vertical in a row): `flex-start` = top, `center` = middle, `flex-end` = bottom. |
| `align-content` | keyframes (wrap step) | Aligns **several lines** of items when `flex-wrap: wrap` creates more than one line. It has no effect when there is only one line. |
| `flex-wrap` | `.container` + keyframes | `nowrap` keeps everything on one line; `wrap` lets items move onto new lines. |
| `gap` (`column-gap`, `row-gap`) | `.container` + keyframes | Adds space between the items without using margins. A large `column-gap` forces the boxes to wrap. |
| `display: flex` + `justify-content` + `align-items` | `.box` | Centres the "Box N" text inside each box. |

### Animation properties

| Property | Value | What it does |
|----------|-------|--------------|
| `@keyframes moveBoxes` | 12 steps | Defines the Flexbox values for each position. |
| `animation-duration` | `72s` | One full loop = 12 steps × 6 seconds. |
| `animation-timing-function` | `step-end` | `justify-content` and `align-items` are keywords, so they cannot blend smoothly. `step-end` holds each position for the full 6 seconds, then jumps to the next. |
| `animation-iteration-count` | `infinite` | The animation repeats forever. |
| `animation-play-state: paused` | on `:hover` | Freezes the animation while the mouse is over the page. |

## 5. The 9 Positions (flex-direction: row)

| # | Position | `justify-content` | `align-items` | CSS code in `@keyframes` |
|---|----------|-------------------|---------------|--------------------------|
| 1 | Top Left | `flex-start` | `flex-start` | `0% { justify-content: flex-start; align-items: flex-start; }` |
| 2 | Top Center | `center` | `flex-start` | `8.33% { justify-content: center; align-items: flex-start; }` |
| 3 | Top Right | `flex-end` | `flex-start` | `16.66% { justify-content: flex-end; align-items: flex-start; }` |
| 4 | Middle Left | `flex-start` | `center` | `25% { justify-content: flex-start; align-items: center; }` |
| 5 | Center | `center` | `center` | `33.33% { justify-content: center; align-items: center; }` |
| 6 | Middle Right | `flex-end` | `center` | `41.66% { justify-content: flex-end; align-items: center; }` |
| 7 | Bottom Left | `flex-start` | `flex-end` | `50% { justify-content: flex-start; align-items: flex-end; }` |
| 8 | Bottom Center | `center` | `flex-end` | `58.33% { justify-content: center; align-items: flex-end; }` |
| 9 | Bottom Right | `flex-end` | `flex-end` | `66.66% { justify-content: flex-end; align-items: flex-end; }` |

### Extra layouts (column and wrap)

| # | Layout | CSS code in `@keyframes` |
|---|--------|--------------------------|
| 10 | Column, centred | `75% { flex-direction: column; flex-wrap: nowrap; justify-content: center; align-items: center; }` |
| 11 | Column, spread on the right | `83.33% { flex-direction: column; flex-wrap: nowrap; justify-content: space-between; align-items: flex-end; }` |
| 12 | Wrap on several lines | `91.66% { flex-direction: row; flex-wrap: wrap; justify-content: space-around; align-items: center; align-content: space-around; column-gap: 22vw; row-gap: 12vh; }` |

At `100%` everything is reset to Top Left so the loop restarts cleanly.

**Remember:** when `flex-direction` is `column`, the axes swap – `justify-content`
works **vertically** and `align-items` works **horizontally**.

## 6. Screenshots

### The 9 positions

| Top Left | Top Center | Top Right |
|:--:|:--:|:--:|
| ![Top Left](screenshots/01-top-left.png) | ![Top Center](screenshots/02-top-center.png) | ![Top Right](screenshots/03-top-right.png) |

| Middle Left | Center | Middle Right |
|:--:|:--:|:--:|
| ![Middle Left](screenshots/04-middle-left.png) | ![Center](screenshots/05-center.png) | ![Middle Right](screenshots/06-middle-right.png) |

| Bottom Left | Bottom Center | Bottom Right |
|:--:|:--:|:--:|
| ![Bottom Left](screenshots/07-bottom-left.png) | ![Bottom Center](screenshots/08-bottom-center.png) | ![Bottom Right](screenshots/09-bottom-right.png) |

### Extra layouts

| Column, centred | Column, space-between | Wrap on several lines |
|:--:|:--:|:--:|
| ![Column centred](screenshots/10-column-center.png) | ![Column space-between](screenshots/11-column-space-between.png) | ![Wrap layout](screenshots/12-wrap-layout.png) |

## 7. Requirements Checklist

- [x] Flex container fills the full screen (`height: 100vh`)
- [x] 6 boxes, each with its own colour and number
- [x] All 9 positions placed with Flexbox only
- [x] `@keyframes` animation with `animation-iteration-count: infinite`
- [x] Extra layout using `flex-direction: column` and `flex-wrap: wrap`
- [x] HTML and CSS only – no JavaScript
- [x] No Grid, no `position: absolute`, no margins for positioning
- [x] Separate `style.css`, commented code, meaningful class names

## 8. Video

🎥 Watch the explanation of every position here: `PASTE YOUR VIDEO LINK HERE`
