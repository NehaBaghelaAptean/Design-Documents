# Chat Components

> **Source:** GE Astronaut Design System · [Figma node 21855-13615](https://www.figma.com/design/yck1tcUXgdQ5aYX6iUAwrO/GE---Astronaut-Design-System?node-id=21855-13615)  
> **DevExtreme:** `dx-chat`  
> **Last updated:** June 2026

---

## Overview

- The **Chat Components** suite (ID 7.14) provides a complete set of ADK building blocks for AI-assistant chat interfaces within the GE Edge One / App Composer platform.
- Built on `dx-chat` (DevExtreme), the system uses the GE Astronaut ADK light-theme token set with a branded yellow accent (`#fcd515`) and the Germanedge Sans Condensed type family.
- The suite covers eleven named sub-components: **Chat Bubble**, **Chat Row**, **Time Stamp**, **Response Chat Row**, **Chat Input**, **Suggested Prompt**, **Chat History**, **Chat History List Item**, **Chat Search Results**, **New Chat** (intro screen), and **Chat Intro**.
- A standalone **Chatbot Character** (Major Tom astronaut avatar) provides a consistent AI personality marker used across the New Chat and Chat Intro surfaces.
- Layouts come in two modes: **Responsive** (328 px panel, suitable for embedded side drawers) and **Full Screen** (868 px content area with a 276 px sidebar).
- Use when a product requires a persistent, conversational AI assistant for guided workflows, search augmentation, or contextual help within the Edge One shell.

---

## Specs

### Tokens

| Token | Description |
|---|---|
| **Chat/Chat Bubble Text Default** | Message text color inside the user bubble. Value: `#3f3e3d` (ADK 80). |
| **Chat/Corner radius/Corner radius list item** | Border radius of Chat History list items. Value: `2 px`. |
| **Colors/Brand/Brand 100** | User bubble fill and primary action color. Value: `#fcd515` (GE Yellow). |
| **Surface/Default** | Response bubble and container backgrounds. Value: `#ffffff`. |
| **Input/Default BG** | Text area background in the Chat Input default state. Value: `#f2f2f2`. |
| **Input/Default Outline** | Text area border in the Chat Input default state. Value: `#e7e6e6`. |
| **Input/Active Text Default** | Text color when user is typing. Value: `#3f3e3d`. |
| **Input/Active Filled Title** | Placeholder/label color when the input is active-filled. Value: `#878686` (ADK 50). |
| **Status/Danger** | Error state color on the Response Chat Row. Value: `#f93838`. |
| **Text/Default** | Body text across all chat surfaces. Value: `#3f3e3d`. |
| **Text/Subtle** | Timestamps, disclaimers, secondary labels. Value: `#6f6e6d`. |
| **Surface/Hover** | List item hover and active background. Value: `#e7e6e6`. |
| **Buttons/Ghost/Button Default BG** | Transparent background for ghost action buttons. Value: `transparent`. |
| **Buttons/Primary/Button Default BG** | Send button fill. Value: `#fcd515`. |
| **Elevation/ADK Base** | Drop shadow on elevated surfaces. Value: `0 1px 4px rgba(0,0,0,0.18)`. |

---

### Anatomy

The Chat Row is the primary atomic unit. It composes a **Chat Bubble** (the message container) with a **Time Stamp** below-right. The Response Chat Row adds a **feedback action bar** and can enter an error state.

**Chat Bubble (User):** Yellow rectangle (#fcd515, rx=4) containing the user's message text in `#3f3e3d`. Annotated parts: A: Message Text (body copy), B: Bubble Surface (brand fill), C: Bubble Container (rx=4, p=16).

**Chat Input:** A dark context tag pill above a light-gray text area with a circular send button to the right and a disclaimer line below. Annotated parts: D: Context Tag (dark bg, yellow text), E: Text Area (Input/Default BG), F: Send Button (ghost → primary), G: Disclaimer Text (Text/Subtle), H: Time Stamp (Body/Regular/body-00).

| Part | Name | Layer / Token | Description |
|---|---|---|---|
| A | Message Text | `Chat/Chat Bubble Text Default` | User-typed message body. GermanedgeSansCn, 14px, color #3f3e3d. |
| B | Bubble Surface | `Colors/Brand/Brand 100` | Yellow fill (#fcd515) distinguishes the user's message from assistant responses. |
| C | Bubble Container | `ADK / Chat / Chat Bubble` | Wrapper with rx=4, padding 16px. Width adapts to text up to a max-width. |
| D | Context Tag | `Tags/Tag Default BG` (#3f3e3d) | Labels the assistant identity (e.g. "Germanedge GPT") above the text area. Text: #fcd515. |
| E | Text Area | `Input/Default BG` | Multi-line input for user messages. Background #f2f2f2, border #e7e6e6, rx=2. |
| F | Send Button | `Buttons/Primary` | Circular ghost button (default) that becomes primary-filled when text is present. |
| G | Disclaimer | `Text/Subtle` | "AI can make mistakes…" notice. GermanedgeSansCn, 10px, color #6f6e6d. |
| H | Time Stamp | `Body/Regular/body-00` | Displayed bottom-right of each message row. GermanedgeSansCn, 10px, color #6f6e6d. |

---

### Structure

The Chat page layout follows a two-column shell in full-screen mode and a single-column stack in responsive mode.

- **Navigation Bar** (`ADK / Navigation bar`) — top, full width, 72 px tall.
- **Chat Sidebar** — 276 px wide column; contains the "Assistant" headline, horizontal rules, navigation links, a grouped chat-history scroll list, and an "All Chats" link.
- **Chat Container** — remaining width (1356 px in full screen); contains:
  - **Chat Header** — 60 px, houses the conversation title and overflow actions.
  - **Conversation Scroll Area** — vertically scrollable list of `Chat Row` and `Response Chat Row` instances.
  - **Input and Warning Zone** — fixed to the bottom; from top: up to 3 `Suggested Prompt` chips, then the `Chat Input` block.
- **Chat History Sidebar** (in History/Search mode) — replaces the conversation area with a headline, a search input, and a grouped list of `Chat Search Results` and conflict cards.

---

### Styling

Default and Disabled states compared across the primary sub-components.

| State | Context Tag | Text Area BG | Text Area Border | Send Button | Text Color |
|---|---|---|---|---|---|
| Default (empty) | #3f3e3d fill, #fcd515 text | #f2f2f2 | #e7e6e6 | Ghost (transparent / border #e7e6e6) | Placeholder #cfcece |
| Active (typing) | #3f3e3d fill, #fcd515 text | #f2f2f2 | #3f3e3d (strong) | Primary (#fcd515 fill) | #3f3e3d |
| Disabled | #cfcece fill, #ffffff text | #f2f2f2 (50% opacity) | #e7e6e6 | #f2f2f2 fill, icon #cfcece | #cfcece (all) |
| Response — Default | — | #ffffff | #e7e6e6 | — | #3f3e3d |
| Response — Error | — | #ffffff | #f93838 (1px) | — | #f93838 (error text) |

---

## Guidelines

### Usage

- Use the **Chat Components suite** when a product area requires a persistent AI assistant — not for simple FAQ modals or one-off tooltip interactions.
- Always open the chat experience with the **New Chat / Chat Intro** state so users understand who they are talking to and what the assistant can do.
- Surface 1–3 **Suggested Prompts** contextually relevant to the current workflow; do not show prompts that are too generic ("Tell me more").
- Display the **Context Tag** ("Germanedge GPT") persistently above the input to maintain AI identity clarity — do not remove it even in compact layouts.
- Keep the **Disclaimer** visible at all times. Do not truncate or hide it; it is a required legal element.
- Place **Chat History** in the sidebar (full-screen) or in a secondary panel (responsive); do not mix it into the active conversation scroll area.
- Use **feedback buttons** (thumbs up/down) on every Response Chat Row so users can signal quality — wire them to the feedback collection endpoint.
- Limit the Response Chat Row error state to genuine API/generation failures. Do not use it for validation errors on the input.

---

### When to Use / When Not to Use

- ✅ The product needs a persistent, multi-turn AI assistant integrated into a workflow screen.
- ✅ Users need to ask contextual questions about the data or actions visible on the current page.
- ✅ A searchable history of past AI sessions has value for repeat users (e.g. support or configuration workflows).
- ✅ The team has a live `dxChat` backend with streaming or polling for assistant replies.
- ❌ You only need a single-question FAQ widget — use a Tooltip or Modal instead.
- ❌ The assistant is purely decorative or informational with no actual LLM backing — do not create the expectation of a chat interaction.
- ❌ The feature must fit in fewer than 360 px of horizontal space — the responsive Chat Input still requires 324 px minimum.
- ❌ The product already has a Floating Action Button for AI help; avoid placing two concurrent chat entry points on the same screen.

---

## Accessibility

> **TIP:** The `dxChat` widget ships with built-in ARIA live region support. Always configure `aria-label` on the root element and set the message list region to `role="log"` so screen readers announce new messages automatically.

- **ARIA roles:** The conversation container must use `role="log"` with `aria-live="polite"`. Incoming assistant messages should be appended to this region so assistive technology announces them without interrupting the user.
- **Chat Input:** The text area must have a visible `<label>` or an `aria-label` attribute (e.g. "Message Germanedge GPT"). Do not rely solely on the placeholder text.
- **Send Button:** Must have an accessible name via `aria-label="Send message"` since it uses only an icon glyph.
- **Suggested Prompts:** Each chip must be a `<button>` element. Announce the full prompt text as the button label, not just "Prompt 1".
- **Feedback Buttons:** Label each as "Thumbs up — helpful" and "Thumbs down — not helpful". Toggle state should update `aria-pressed`.
- **Keyboard navigation:** Tab moves through: Text Area → Send Button → Suggested Prompt chips → Chat History list items. Arrow keys scroll the conversation. Enter submits the input when focus is on Send.
- **Focus ring:** Use a 2 px dashed outline in `#1a88b7` (ADK Inline Link) on all interactive elements. Do not suppress `:focus-visible` styling.
- **Touch targets:** All interactive elements must be at minimum 44×44 px in touch contexts, even if visually smaller.
- **Error state:** When the Response Chat Row enters the error state, the error text must be wrapped in an `aria-live="assertive"` region so it is announced immediately.
- **Color contrast:** Yellow (#fcd515) bubble text (#3f3e3d) achieves 7.3:1 — passes WCAG AA and AAA. Red error text (#f93838) on white passes AA at body sizes above 14 px.

> **WARNING — Do Not Detach:** Do not detach the `ADK / Chat / Chat Input` or `ADK / Chat / Response Chat Row` symbols in Figma. Token bindings are maintained at the symbol level. Detached instances will not receive theme or token updates.

---

## Specs — Sub-component States

### Chat History List Item

The list item shows four interaction states. All share the 244×26 px container with `rx=2`.

| State | Trigger | Background | Text Color | Border | Overflow (···) |
|---|---|---|---|---|---|
| Default | At rest | #ffffff | #3f3e3d | #e7e6e6 (1px) | Hidden |
| Hover | `:hover` | #e7e6e6 | #3f3e3d | None | Hidden |
| Active | Currently selected conversation | #e7e6e6 | #3f3e3d (semibold) | #3f3e3d (1px) | Visible |
| Disabled | `.dx-state-disabled` | #ffffff (50% opacity) | #cfcece | #e7e6e6 | Hidden |

### Response Chat Row

| State | Trigger | Surface | Text | Border | Feedback Buttons |
|---|---|---|---|---|---|
| Default | Successful AI reply | #ffffff | #3f3e3d | #e7e6e6 dashed (bottom) | Visible (thumbs +/−) |
| Error | Generation or network failure | #ffffff | #f93838 | #f93838 (1px, left accent) | Hidden |

### Chat Input

| State | Trigger | Text Area Border | Send Button | Placeholder |
|---|---|---|---|---|
| Default (empty) | No text in textarea | #e7e6e6 | Ghost / transparent | #cfcece "Ask me anything…" |
| Active (typing) | User is typing | #3f3e3d (strong) | Primary #fcd515 fill | Replaced by user text |
| Sending | Submit in-flight | #e7e6e6 | Disabled / spinner | Input locked |
| Disabled | Response loading or chat locked | #e7e6e6 (muted) | #cfcece fill | #e7e6e6 |

---

## Responsive vs Full-Screen Layout

Chat Components ship in two layout modes that share the same sub-components but differ in container width, sidebar visibility, and headline treatment.

**Responsive:** Single-column panel at 328 px. Chat history is hidden behind the Chat Header overflow menu. Major Tom avatar is ~48 px. The New Chat headline wraps across two lines.

**Full Screen:** Two-column shell at 1728 px total (276 px sidebar + 1356 px chat container). Chat history is always visible in the left sidebar. Major Tom avatar is 74 px. The New Chat headline is a single bold line.

| Property | Responsive | Full Screen |
|---|---|---|
| Container width | 328 px | 868 px content + 276 px sidebar |
| Sidebar (chat history) | Hidden — accessed via Chat Header overflow | Always visible left column, 276 px |
| New Chat headline | Two-line compact | Single-line large |
| Avatar (Major Tom) | ~48 px circle | 74 px circle |
| Chat Input width | 324 px | 868 px |
| Response Chat Row width | 328 px | 868 px |
| Suggested Prompts | Stacked vertically, 161 px wide chips | Horizontal row, 161–284 px wide chips |
| Breakpoint trigger | < 1024 px (embedded drawer / mobile) | ≥ 1024 px (desktop full-page) |

---

## Chatbot Character — Major Tom

Major Tom is the branded AI personality avatar for the GE Edge One assistant. It appears in the **New Chat** and **Chat Intro** states as the AI's identity marker. The avatar is composed of four annotated parts: **A: Outer Circle** (brand yellow #fcd515, r=74) — the clipping boundary and background fill; **B: Visor / Face Shield** (dark fill #1a1510, rx=26 ry=24) — the dark face window with a subtle white reflection glint; **C: Helmet Shell** (amber tones, r=38) — the rounded helmet outer form in darker yellow variants; **D: Suit Body / Torso** (darker yellow ellipse) — the shoulder/chest area visible beneath the helmet, including a small suit badge detail.

| Property | Value |
|---|---|
| Figma component name | `ADK / Chat / Major Tom` |
| Node ID | `21908:2510` |
| Dimensions | 74×74 px (circle) |
| Background fill | `Colors/Brand/Brand 100` → #fcd515 |
| Used in | New Chat (Responsive + Full Screen), Chat Intro (Responsive + Full Screen) |
| Do not use in | Individual conversation message rows — no avatar in the message thread |
| Alt text | "Germanedge GPT assistant avatar" |

- Major Tom is a **fixed, non-customisable** brand asset. Do not replace it with a generic robot icon or a company logo.
- In responsive layouts the avatar sits **left of the headline** on the New Chat screen. In full-screen it sits **above the headline**.
- The avatar must not appear inside the message thread (conversation scroll area) — it is solely an onboarding/intro element.
- Always wrap the avatar in `<img alt="Germanedge GPT assistant avatar">` or an equivalent ARIA-labelled container.

> **TIP:** When embedding the **New Chat** component in a responsive drawer (< 1024 px), use `Type=Responsive` (328×182 px) not `Type=Full Screen`. The Full Screen variant's large bold headline will overflow at narrow widths.
