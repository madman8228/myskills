# PWA Implementation Checklist

## Use Case

Use this checklist before shipping a PWA feature, during review, or when auditing an existing app.

## Cache And Offline

- Are HTML and dynamic content using a strategy different from static assets?
- Are cache names versioned?
- Are old caches cleaned during Service Worker activation?
- Are TTL rules defined per resource type?
- Does offline navigation avoid blank screens?
- Are key user actions saved locally before remote submission?
- Is sync state visible to the user?

## Manifest And Install

- Is `start_url` aligned with the highest-value entry point?
- Is `display` mode chosen intentionally?
- Are icons provided in multiple sizes?
- Has iOS icon cropping been considered?
- Is install prompting delayed until after value has been demonstrated?
- Does install copy explain the practical benefit?

## Loading Performance

- Are first-screen CSS and JS treated as critical resources?
- Are below-the-fold assets deferred or lazily loaded?
- Are images responsive and progressively loaded where useful?
- Do custom fonts have a fallback rendering strategy?

## Device APIs

- Are permissions requested only when needed?
- Does the UI explain why each permission is requested?
- Are battery or bandwidth-heavy calls minimized?
- Can camera or upload actions be previewed before final submission?

## Push And Re-Engagement

- Are notifications segmented by user value or behavior?
- Is each notification actionable and specific?
- Are send times aligned with user behavior?
- Can users control notification type or frequency?

## Background Sync

- Is exponential backoff implemented for network retries?
- Are server-side failures handled differently from network failures?
- Are critical operations logged locally for recovery?
- Can the user see sync progress and failure reasons?

## Cross-Device Continuity

- Does the app preserve meaningful context across devices?
- Are layouts adapted by device capability, not only viewport width?
- Are touch and keyboard workflows both considered where relevant?

## Monitoring

- Are Service Worker startup issues observable?
- Is cache hit rate tracked?
- Is background sync success rate tracked?
- Are alerts framed in user-impact terms?

## Decision Gate

If several answers above are `no`, the feature is not truly PWA-ready even if the basic install and offline plumbing already exists.

## Last Updated

- 2026-05-09
