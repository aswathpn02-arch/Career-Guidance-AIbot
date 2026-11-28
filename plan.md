# Career Guidance Chatbot — Project Plan

## Product and implementation approach

Build a responsive, single-page AI career guide for people exploring possible roles or planning a transition. The main experience is a chat conversation; concise suggested prompts help users ask about career options, day-to-day work, technical skills, soft skills, and learning resources. The assistant should give basic, accessible guidance, ask a brief follow-up when the user's interests or experience are unclear, and avoid presenting career outcomes as guarantees.

The React frontend will submit the conversation to an Express `POST /api/career-chat` endpoint. The server will call the Manus-managed OpenAI-compatible chat endpoint using `MANUS_API_URL` and the server-only `MANUS_API_KEY`; no provider key is exposed to the browser. Keep the endpoint stateless. Store recent messages in browser `localStorage` for convenience, with a clear-chat action; no managed database is needed for this first version. Handle missing platform credentials, upstream errors, empty output, pending requests, and retry without discarding the user's draft.

## Project structure

- `client/src/pages/Home.tsx` — responsive conversation screen, starter prompts, message list, composer, loading/error states, browser-side history.
- `client/src/index.css` — app-specific design tokens, responsive layout, message styling, focus and motion rules.
- `client/index.html` — page title and document metadata.
- `client/public/manus-routes.json` — route manifest for the single `/` page, available before the first development-server start.
- `server/careerChat.ts` — career-guide system prompt, request validation, and managed LLM call/error handling.
- `server/_core/index.ts` — register the JSON chat endpoint ahead of the frontend fallback.
- `plan.md`, `TODO.md` — design/implementation decisions and user-visible outcome criteria.

The existing React/Express template and its pinned dependencies remain in place. The app uses the existing Express server as the secure API boundary and the existing Vite/production serving setup for the UI.

## Design

### Design movement

An editorial “career field-notes” interface: a calm, focused digital workbench with the visual character of a modern learning studio, shaped by the supplied dark navy and teal reference.

### Core principles

1. Make the next useful question obvious without making the experience feel like a form.
2. Keep answers readable and scannable, separating role context, technical skills, people skills, and learning next steps.
3. Use clear hierarchy and restrained color so the user's exploration remains the focal point.
4. Make the interface useful on narrow screens and keyboard-accessible throughout.

### Color philosophy

Deep ink/navy surfaces provide a grounded, focused backdrop; softly lifted slate panels distinguish navigation and conversation; bright teal is the ownable accent for active states, assistant identity, and helpful action. Warm off-white body text and muted blue-grey secondary text sustain legibility without harsh contrast. Use color as navigation, not decoration.

### Layout paradigm

A desktop two-part workbench: a compact fixed-width left rail for identity, new conversation, and a few example questions, paired with a wider conversation canvas whose header, transcript, and composer form one clear vertical flow. On mobile, collapse the rail into a slim top header and let the chat fill the viewport. Avoid dense dashboards and unnecessary cards.

### Signature elements

- A small teal compass/spark mark and “Pathfinder” wordmark as the identity of the guide.
- Assistant replies presented as clean editorial notes with subtle teal edge/label cues, not generic speech bubbles.
- Starter questions as understated outlined chips that seed a conversation in one tap.

### Interaction philosophy and animation

Keep interactions direct and predictable: starter prompts populate and send, Enter submits (Shift+Enter inserts a newline), the send action is disabled only when it cannot be used, and clear chat asks for no destructive external confirmation because it affects only this browser's stored conversation. Show a compact “thinking” state immediately, preserve user input on failure, and offer an explicit retry. Use brief 150–220 ms opacity/translate transitions for message arrival and hover/focus; honor `prefers-reduced-motion` and avoid decorative looping motion.

### Typography system

Use a clean sans-serif stack with a strong modern grotesk feel for headings and controls, system fallbacks for reliability. Use a clear scale: compact uppercase/letter-spaced labels for metadata, 14–16 px body copy with generous line height, 26–34 px page heading, and 12–13 px quiet helper text. Keep line length around 65–75 characters in the conversation.

### Brand essence, voice, and identity

Positioning: “A steady first guide for turning career curiosity into a practical next step.” Personality: thoughtful, encouraging, practical. Headlines are concise and specific; CTAs are action-oriented; microcopy is warm but never patronizing. Example lines: “Find a path that fits how you think.” and “Tell me what you enjoy, and we’ll explore from there.” The wordmark pairs a distinctive compass/spark glyph with the compact “Pathfinder” logotype. Signature brand color: luminous teal against midnight navy.
