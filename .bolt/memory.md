# Project memory

## Product intent & audience

- Luxury hotel marketing website for **Sousse Pearl Marriott Resort & Spa** (Sousse, Tunisia), imported from GitHub into Bolt.
- Guests/prospective visitors browsing rooms, amenities, hotel imagery; primary goals are room exploration and booking.
- Site is complete per owner; current work is enhancement-only (no rebuilds, preserve existing components, data, and authentic photography).

## Brand personality & voice

- Premium international five-star resort tone: elegant, persuasive, refined; no generic dashboard aesthetics.

## Visual design & UX direction

- Existing **dark luxury design system** with real architectural lighting on hotel imagery; new UI must harmonize (no flashing/neon excess).
- Preferred pattern: refined iOS-inspired **glassmorphism** (translucent surfaces, backdrop blur, subtle glass borders/reflections, soft shadows, sophisticated typography, smooth transitions, high readability).
- Stars under logo: exactly 4 illuminated golden-glow stars + 1 clearly dimmed (subtle, aligned, proportionate).
- Hero: cinematic **scroll-controlled sunset→night** transition on the original building photo (sticky/pinned hero, reversible, scroll-linked progress; no autoplay/timers/video; not a simple brightness filter). Golden sunset → twilight (orange/purple/deep blue) → deep navy night with lit architecture.
- Interactions: visual click/tap date picking (no typed date fields), range highlighting, invalid ranges prevented; image galleries with smooth transitions, thumbnails/indicators, prev/next, full-screen, like/favorite.
- Non-negotiables: no horizontal overflow, responsive desktop/tablet/mobile, accessible keyboard support, reduced-motion respected, minimal JS/rendering cost.

## Decisions, constraints & rationale

- **Project files are missing in the workspace** (only placeholder README, empty package-lock.json); GitHub import did not complete. Assistant declined to rebuild from scratch per owner's enhancement-only rules and asked owner to re-import or re-supply files. All six tasks are pending until code exists.
- Standing constraints once implemented: reuse existing components; no duplicate components/booking flows; one primary Book Now inside new glass panel (old standalone Explore Room + redundant Book Now to be removed); gallery syncs to selected room; calendar must integrate with real booking flow; never invent room specs, availability, or reviews — show only verified data; preserve authentic photos.

## Open questions & assumptions

- Has the GitHub import been retried / project files restored? (Blocks all work.)
- Availability: does real availability data exist for the booking system? (If not, availability claims must be omitted.)
- Which rooms have multiple authentic photos; is genuine rating/review data available?
- Verified room data coverage (size, view, bed config, capacity) — only display fields that exist in project data.