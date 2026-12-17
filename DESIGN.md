# Design system

## Use scene

Students check the dashboard between classes on a laptop or phone, often in short sessions and mixed lighting. The page should remain calm enough for repeated daily use while making the next task obvious.

## Direction

An operations dashboard for learning, built around a recognizable course table and clear reminders. Use Taipei Tech blue for navigation and actions, warm amber only for due or pending states, and neutral white surfaces for long reading. The home view ends after the course table and reminders; course exploration and campus information are separate left-rail destinations, and the header wordmark returns to the home view.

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

- Fixed desktop navigation rail with clear grouped links and an active destination state.
- White top bar with the clickable Taipei Tech wordmark; destination switching happens in the left rail.
- Wide, horizontally scrollable course table; emphasize meaningful nonzero counts.
- Assignment list and assignment detail replace the course table and right rail in the same central area; never stack them. Each has its own URL hash and a visible back link.
- Right rail groups reminders by task and date; avoid turning every row into a card.
- Keep secondary calendar and completed-course cards off the home view; preserve the course list and immediate reminders as the daily focus.
- Use thin rules and one restrained border treatment. Avoid nested cards, decorative gradients, oversized hero metrics, and large banners.

## Responsive behavior

At tablet widths, reminders move below courses and lower modules reflow. At phone widths, navigation becomes a drawer, table remains horizontally scrollable with course names visible, and lower content stacks in task order.

## Data integrity

The HTML prototype uses sample content only. Keep an unobtrusive but visible notice that data is illustrative until the app is connected to the authenticated iStudy services.
