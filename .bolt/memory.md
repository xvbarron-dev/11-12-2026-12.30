# Project memory

## Product intent & audience

- Luxury hotel marketing website for **Sousse Pearl Marriott Resort & Spa** (Sousse, Tunisia), intended for guests/prospective visitors browsing rooms, amenities, hotel imagery; primary goals are room exploration and booking.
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

- **Source repository verified empty of site code.** Direct clone of `xvbarron-dev/11-12-2026-12.30` confirmed it contains only a README (repo name), empty package list, a settings file, and a Bolt notes/memory file — no pages, components, images, or booking code. Re-importing this repo cannot work; owner must supply the correct source.
- Suggested recovery paths (given to owner): (1) identify the correct GitHub repo under `xvbarron-dev` containing the real file tree, (2) continue from the original Bolt project where version history/files live, or (3) paste key files into chat for manual placement. All six enhancement tasks remain blocked until real code exists.
- Standing constraints once implemented: reuse existing components; no duplicate components/booking flows; one primary Book Now inside new glass panel (old standalone Explore Room + redundant Book Now to be removed); gallery syncs to selected room; calendar must integrate with real booking flow; never invent room specs, availability, or reviews — show only verified data; preserve authentic photos.

## Open questions & assumptions

- Which source actually holds the site: another GitHub repo, the original Bolt project, or local files? (Blocks all work; current repo confirmed empty.)
- Availability: does real availability data exist for the booking system? (If not, availability claims must be omitted.)
- Which rooms have multiple authentic photos; is genuine rating/review data available?
- Verified room data coverage (size, view, bed config, capacity) — only display fields that exist in project data.