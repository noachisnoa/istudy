# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

static HTML, CSS, and JavaScript; selected for a standalone, host-anywhere prototype as requested.

## Users

NTUT students checking courses, work, exams, announcements, and campus information during their school day.

## Product Purpose

Make the student's daily learning environment the first page after sign-in. Success means students can find a course or an urgent learning task immediately, without opening a separate personal menu.

## Positioning

The student home combines NTUT course access and learning reminders in one working entry point.

## Operating Context

Students use the dashboard between classes on desktop and mobile, often to open a course, check deadlines, or review a recent notice.

## Capabilities and Constraints

- My Courses is the primary content and retains a table-based browsing pattern.
- Assignments, upcoming exams, and course announcements appear beside the course list.
- Course discovery and campus information are separate destinations in the left navigation; they are not repeated in a home-page card row.
- The home page ends after the course table and learning reminders. Calendar and completed-course shortcuts are omitted from the home page because they are secondary destinations.
- The assignment workspace opens from the home page's pending-work reminder, with no duplicate My Assignments sidebar item. It groups only courses with open work, opens assignment instructions and upload details, and keeps a submitted file available for review during the current browser session. Submission is a prototype and does not upload to iStudy.
- Learning History means courses completed in prior academic years and terms; it does not mean weekly activity or study time.
- My Settings belongs in the student account menu.
- This repository starts without application code or backend data. All displayed names, counts, and dates are illustrative and must be replaced by authenticated iStudy data before production use.

## Brand Commitments

Retain the Taipei Tech / NTUT identity, Traditional Chinese interface, and blue as the primary brand color. Keep the learning environment prominent and avoid a large marketing banner.

## Evidence on Hand

- User-provided iStudy screenshot and current Figma dashboard direction.
- User-provided course list and learning-history definition.
- No live student account data or production API credentials are present.

## Product Principles

1. Put current courses first.
2. Make urgent learning tasks scannable.
3. Keep historical course records distinct from current activity.
4. Preserve the university's recognizable identity.

## Accessibility & Inclusion

Use semantic landmarks, keyboard-operable controls, visible focus, and Traditional Chinese labels. Responsive behavior must preserve the same task order on narrow screens.
