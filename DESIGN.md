# Design system

## Use scene

Students check the dashboard between classes on a laptop or phone, often in short sessions and mixed lighting. The page should remain calm enough for repeated daily use while making the next task obvious.

## Direction

An operations dashboard for learning, built around a recognizable course table and clear reminders. Use Taipei Tech blue for navigation and actions, warm amber only for due or pending states, and neutral white surfaces for long reading. The existing Figma brief pins the structure: courses lead, reminders sit beside them, and supporting history and campus information follow below.

## Palette

- Brand / primary action: `#075FA8`
- Deep ink: `#15324B`
- Body text: `#334B60`
- Muted text: `#52697D`
- Page ground: `#F3F6F9`
- Surface: `#FFFFFF`
- Rule: `#DCE5EC`
- Selected surface: `#EAF3FA`
- Pending: `#9A5700` on `#FFF2D8`
- Success / completed: `#1D6B51` on `#E9F4EF`

## Type and spacing

Use Traditional Chinese UI system fonts (`Noto Sans TC`, `Microsoft JhengHei`, then system sans). Body text starts at 14px, controls at 14px, section headings at 18–20px, and page heading at 26px. Use a 4px base spacing scale: 4, 8, 12, 16, 24, 32, 40.

## Components and layout

- Fixed desktop navigation rail with clear grouped links and an active course state. Keep course discovery in the top navigation only; avoid repeating primary destinations in the rail.
- White top bar with compact primary navigation and a student account menu.
- Wide, horizontally scrollable course table; emphasize meaningful nonzero counts.
- Right rail groups reminders by task and date; avoid turning every row into a card.
- Lower modules use content-specific layouts: a unified personal agenda with school calendar dates, term history list, and campus links. Align module card edges on desktop.
- Use thin rules and one restrained border treatment. Avoid nested cards, decorative gradients, oversized hero metrics, and large banners.

## Responsive behavior

At tablet widths, reminders move below courses and lower modules reflow. At phone widths, navigation becomes a drawer, table remains horizontally scrollable with course names visible, and lower content stacks in task order.

## Data integrity

The HTML prototype uses sample content only. Keep an unobtrusive but visible notice that data is illustrative until the app is connected to the authenticated iStudy services.
