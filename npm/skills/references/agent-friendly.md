# Agent-friendly markup

AI agents that browse for people (booking, buying, signing up) read a page three ways: a screenshot, the HTML and the accessibility tree. Google's web.dev guide "Build agent-friendly websites" (https://web.dev/articles/ai-agent-site-ux) lists what lets them find and use a page's controls. These are accessibility rules too: they never change how a page looks.

## When to use

- Writing or editing a page, layout or component that has buttons, links or form fields.
- Working a `cli_technical_fix` with `check_id: agent_ready_markup`. SEOAgent loaded the site in Chrome and its `recommended_fix` names each element by text, classes and size. Find the component that renders it and fix it there once, not page by page.

## Rules

1. **Actions are buttons, navigation is links.** `<button type="button">` (or `type="submit"` in a form) for anything that does something on the page; `<a href="…">` for anything that goes to another page. Never a clickable `<div>` or `<span>`. If a library forces another element, give it `role="button"` and `tabindex="0"`, and handle Enter and Space.
2. **Every link has a real `href`.** No `<a>` without `href`, and no `href="#"` or `javascript:` for an action: that is a button.
3. **Every field has a label tied to it.** `<label for="email">` with `id="email"` on the field (`htmlFor` in JSX), or the field inside its `<label>`. Use `aria-label` only where there is no visible label. A placeholder is not a label.
4. **Buttons show a pointer.** One global rule in the stylesheet every page loads: `button, [role="button"], summary, input[type="submit"] { cursor: pointer; }`. Tailwind v4's reset no longer sets it.
5. **Nothing invisible on top of a control.** A decorative layer gets `pointer-events: none`. A card made clickable with a stretched link (`a::after { position: absolute; inset: 0 }`) raises its other buttons with `position: relative; z-index: 1`.
6. **Big enough to see.** Every button, link and field is at least 8 × 8 pixels (24 × 24 is better). Grow the hit area with padding, never the icon.
7. **A layout that stays put.** `width` and `height` (or `aspect-ratio`) on images, videos and embeds; reserved space (`min-height`) for anything that loads late; nothing inserted above content already on screen.
8. **Structure.** One `<main>` per page around the page's own content, in the shared layout (header, nav and footer stay outside). One `<h1>`.

## A div that becomes a button, looking the same

Keep its classes and click handler, change the tag, and reset the browser's button styles:

```css
.btn-reset { background: none; border: 0; padding: 0; margin: 0; font: inherit; color: inherit; text-align: inherit; cursor: pointer; }
```

A clickable element that only navigates becomes `<a href>` instead. One with no click behaviour at all keeps its tag and loses the stray `cursor: pointer`. Update any test that finds it by its old tag, and run the project's checks before you commit.

## Leave to the owner

- **Banners, pop-ups and chat widgets** that cover buttons when the page opens. A consent banner is often required: suggest a change, never remove it.
- **Third-party embeds** (chat, reviews, consent tools, ads): their markup is not in the repository. Say so in the ack.
- **WebMCP** (`<form toolname="…">`, `document.modelContext.registerTool`): a proposed standard behind a Chrome origin trial. Add it only when the owner asks.

## After deploy

The free checker at https://seoagent.com/agent-ready-checker runs the same tests in a real Chrome and names what still fails.
