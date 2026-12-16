# Design system

## Use scene

Students check the dashboard between classes on a laptop or phone, often in short sessions and mixed lighting. The page should remain calm enough for repeated daily use while making the next task obvious.

## Direction

An operations dashboard for learning, built around a recognizable course table and clear reminders. Use Taipei Tech blue for navigation and actions, warm amber only for due or pending states, and neutral white surfaces for long reading. The existing Figma brief pins the structure: courses lead, reminders sit beside them, and supporting history and campus information follow below.

## Palette

- Primary indigo: `#0E0B66`
- Teal accent: `#00D7AC` for active indicators and key interaction states
- Pale blue: `#D5EBFF` for selected and supporting surfaces
- Coral: `#FF855C` for due and urgent states
- Lavender: `#8F8CD1` for secondary rules and decorative detail
- Body and muted text use darker indigo-derived tones for readable contrast.
- White surfaces sit on the pale blue page ground; the course table uses a teal header and alternating blue rows.

## Type and spacing

Use Traditional Chinese UI system fonts (`Noto Sans TC`, `Microsoft JhengHei`, then system sans). Body text starts at 14px, controls at 14px, section headings at 18–20px, and page heading at 26px. Use a 4px base spacing scale: 4, 8, 12, 16, 24, 32, 40.

## Components and layout

- Fixed desktop navigation rail with clear grouped links and an active course state. Keep course discovery in the top navigation only; avoid repeating primary destinations in the rail.
- White top bar with the clickable Taipei Tech wordmark, compact primary navigation, and a student account menu.
- Wide, horizontally scrollable course table; emphasize meaningful nonzero counts.
- Right rail groups reminders by task and date; avoid turning every row into a card.
- Below the course dashboard, use compact summary cards, then align the unified agenda, term history, recommended course discovery, and campus information in a four-column row. Keep the final campus column aligned to the reminder rail above.
- Use thin rules and one restrained border treatment. Avoid nested cards, decorative gradients, oversized hero metrics, and large banners.

## Responsive behavior

At tablet widths, reminders move below courses and lower modules reflow. At phone widths, navigation becomes a drawer, table remains horizontally scrollable with course names visible, and lower content stacks in task order.

## Data integrity

The HTML prototype uses sample content only. Keep an unobtrusive but visible notice that data is illustrative until the app is connected to the authenticated iStudy services.
