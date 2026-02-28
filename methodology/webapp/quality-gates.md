# Webapp Quality Gates

Supplemental quality criteria for webapp artifacts. These gates are applied in addition to the standard quality gates defined in `methodology/quality-gates/`. (D-012)

---

## Responsive Design Quality Gate

Applied to every UI story review and QA validation.

### Pass Criteria

- [ ] Every page/view renders correctly at mobile (375px), tablet (768px), and desktop (1280px) breakpoints
- [ ] No horizontal scrollbar appears at any specified breakpoint
- [ ] Text is readable at all breakpoints (minimum 14px body text on mobile)
- [ ] Interactive elements (buttons, links, form inputs) have a minimum touch target of 44x44px on mobile
- [ ] Navigation is accessible at all breakpoints (collapses to mobile-appropriate pattern on small screens)
- [ ] Images scale appropriately and do not overflow their containers
- [ ] Layout shifts do not occur during page load (no content jumping as elements render)

### Fail Criteria

- Any specified breakpoint where the page is unusable (content overlapping, buttons unreachable, text unreadable)
- Container elements with hardcoded pixel widths that prevent fluid layout

---

## Accessibility Quality Gate

Applied to every UI story review and QA validation.

### Pass Criteria

- [ ] Automated accessibility scan (axe-core or equivalent) reports zero critical or serious violations
- [ ] All interactive elements are reachable and operable via keyboard alone (Tab, Enter, Space, Escape, Arrow keys as appropriate)
- [ ] Focus order follows the visual layout and is logical
- [ ] Focus is visible on all interactive elements (no outline:none without a visible replacement)
- [ ] All images have appropriate alt text (meaningful for content images, empty for decorative images)
- [ ] All form inputs have associated labels (visible or via aria-label where design requires)
- [ ] Dynamic content changes (modals, toasts, error messages) are announced to screen readers via aria-live regions or focus management
- [ ] Color is not the sole means of conveying information (errors use icons or text in addition to red)

### Fail Criteria

- Any critical user flow that cannot be completed using keyboard alone
- Form inputs without associated labels
- Interactive elements that are not focusable

---

## Web Performance Quality Gate

Applied to every build and deployment review.

### Pass Criteria

- [ ] Lighthouse Performance score >= 90 on desktop and >= 75 on mobile (simulated 4G)
- [ ] Largest Contentful Paint (LCP) < 2.5 seconds
- [ ] Interaction to Next Paint (INP) < 200 milliseconds
- [ ] Cumulative Layout Shift (CLS) < 0.1
- [ ] Initial JavaScript bundle size < 200KB gzipped (adjustable per project in the architecture)
- [ ] No render-blocking resources that delay First Contentful Paint
- [ ] Images are optimized (appropriate format, responsive sizes, lazy loading for below-fold)

### Fail Criteria

- Lighthouse Performance score < 50 on mobile
- LCP > 4 seconds on simulated 4G connection
- JavaScript bundle size > 500KB gzipped without documented justification

---

## API Contract Completeness Quality Gate

Applied to the architecture document and every API implementation review.

### Pass Criteria

- [ ] Every API endpoint has a defined HTTP method, path, and description
- [ ] Every endpoint has request validation rules documented (required fields, types, constraints)
- [ ] Every endpoint has response shapes documented (success body, error body)
- [ ] Every endpoint has status codes documented (success, client errors, server errors)
- [ ] Every endpoint has authentication requirements specified (public, authenticated, specific roles)
- [ ] Error response format is standardized across all endpoints
- [ ] Pagination approach is specified for list endpoints (cursor vs offset, page size, response metadata)
- [ ] File upload endpoints specify accepted types, size limits, and storage destination

### Fail Criteria

- Any endpoint implemented without a corresponding architecture contract
- Response shapes that differ from the architecture contract without an ADR
- Missing authentication on an endpoint that the architecture specifies as protected

---

## Applying These Gates

- **Reviewer**: Apply all four gates when reviewing webapp code. Reference specific failing criteria in review findings.
- **QA**: Include all four gates in the test strategy. Automate checks where possible (Lighthouse CI, axe-core, contract testing).
- **Developer**: Self-check against these gates before reporting a story as complete.
- **Orchestrator**: These gates supplement, not replace, the standard quality gates. Both must pass.
