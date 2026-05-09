# PWA Experience Optimization

## Context

This document distills reusable engineering and product experience from the source article `PWA体验优化指南：10个经实战验证的开发技巧.md`. Use it as the primary decision guide when designing or reviewing PWA behavior.

## Core Principle

PWA optimization is not feature stacking. Optimize for user confidence across weak network, offline interruption, device switching, and repeated visits.

## Rules

### 1. Cache by resource behavior, not by convenience

- Use `network-first` for fast-changing HTML or content pages.
- Use `cache-first` plus background refresh for static assets such as CSS, JS, and stable media.
- Give different TTLs to different resource classes.
- Version caches and clean obsolete caches on activation.
- Split cache storage by module when the app is large.

### 2. Treat offline as a user trust problem

- Preserve continuity for content the user is likely to need offline.
- Save user actions locally before attempting network submission.
- Show explicit sync state such as `saved locally`, `pending sync`, or `last synced at`.
- Never let offline failure degrade into a blank page or silent data loss.

### 3. Use Manifest to reinforce app identity

- Choose `display` mode based on product type instead of defaulting blindly.
- Set `start_url` to the highest-value return entry for the user.
- Prepare multi-size icons and avoid edge-cropping on iOS.
- Keep splash screen tone aligned with the app to reduce perceived wait time.

### 4. Push notifications must carry concrete value

- Push by user segment, not as a global broadcast.
- Prefer actionable messages over generic marketing copy.
- Match send time to user activity windows.
- Let users control notification frequency and types.

### 5. Rebuild loading priority around first value

- Mark first-screen CSS and JS as critical.
- Defer below-the-fold images and secondary scripts.
- Use progressive image loading and responsive image sizing.
- Avoid invisible text by giving fonts a fallback display strategy.

### 6. Call device capabilities only when the user needs them

- Request permissions just in time, not at app startup.
- Explain why a permission is needed before requesting it.
- Cache short-lived results such as location when repeated requests waste battery.
- Keep camera and upload workflows short and previewable.

### 7. Design background sync for failure, not ideal conditions

- Retry with exponential backoff for network instability.
- Distinguish server errors from network errors and space retries accordingly.
- Keep local logs for critical actions so failures remain recoverable.
- Expose sync progress and failure reasons to the user.

### 8. Build cross-device continuity, not only data sync

- Restore reading position, edit state, and recent context across devices when possible.
- Adapt output quality and layout to device capability.
- Design for capability differences such as touch, keyboard, screen size, and mobility.

### 9. Monitor PWA-specific experience indicators

- Track Service Worker startup cost.
- Track cache hit rate.
- Track background sync success rate.
- Map technical issues to user-visible impact rather than only infra-level percentages.

### 10. Treat install as earned value, not a forced funnel

- Delay install prompts until the user has experienced value.
- Explain why installation helps in practical terms such as offline use or faster return.
- Adjust install guidance per browser behavior.
- Reinforce post-install value with a short orientation.

## Common Mistakes

- Caching everything with one strategy.
- Treating offline support as a technical toggle instead of a full interaction model.
- Prompting for permissions too early.
- Sending generic push notifications that do not help the user do anything.
- Measuring only Lighthouse-style generic metrics and missing PWA-specific failure modes.
- Pushing install prompts before the user trusts the product.

## Decision Heuristics

- If a feature can fail under weak network, design local persistence and visible recovery states first.
- If a device API is optional, request it at the point of intent.
- If a notification cannot be tied to user value, do not send it.
- If a performance optimization does not improve first useful experience, lower its priority.
- If a cross-device experience only syncs data but not context, it is incomplete.

## Example Application

- Content-heavy PWA: prioritize reading continuity, article prefetch, offline fallback, and install timing.
- Form-heavy PWA: prioritize local draft persistence, sync retries, and clear submission state.
- Tool PWA: prioritize standalone mode, fast boot, lightweight install prompts, and reliable background sync.

## Source

- `PWA体验优化指南：10个经实战验证的开发技巧.md`

## Last Updated

- 2026-05-09
