# Linear web application · Design specification

> Portable reference. Screenshots are omitted. Match roles to the local product. The CSS adapter and contrast adjustments are documented in the integration guide.

**16 December 2026** · Authenticated workspace · Default text size · Light, Dark and Classic Dark

This is a reconstruction of a shipping web interface. Use it to design a dense work surface where people scan many records and change one property at a time. The primary evidence is the rendered application. The token names, component boundaries and guidance for new screens are editorial decisions.

[Design](DESIGN.md) · [Components](COMPONENTS.md) · [Tokens](design-tokens.json) · [Integration](../README.md)

## 1. How to use the system

1. **Pick the work surface.** Start with a grouped issue list, a project table, an editable record or a settings group. Their headings, row heights and controls differ.
2. **Choose one theme.** Read `shared` once. Resolve colors from `themes.light`, `themes.dark` or `themes.classicDark`. In this document, `surface.main` abbreviates the selected theme’s `color.surface.main`. Shadow paths sit beside `color`. Values in `darkOnly` have limited evidence and must stay scoped to Dark.
3. **Choose the closest measured variant.** A 24 px composer action, 28 px toolbar action and 32 px settings action serve different contexts. A sample width that contains text changes with localization and available space.
4. **Preserve independent states.** A selected navigation destination, an active view, a checked record and a focused control can coexist. Each has a separate visual channel.
5. **Validate against the fixtures in §9.** Treat unknown values as design decisions requiring review. Leave unsupported roles unresolved in a faithful reconstruction.

**Evidence key** · **M** measured in layout or computed style, high confidence at the sampled state. **D** declared custom property, high confidence in its value, usage may vary. **O** directly observed behavior or appearance. **I** interpretation or implementation guidance. **U** unverified. Measurements are CSS pixels unless specified. All prescriptions for new screens are I. The linked component inventory uses the same key.

## 2. Visual priorities

- **Give the record the first read.** In an issue row the title is 13 px at 500, the identifier 13 px at 450 with tighter tracking, and the date 12 px at 450. Title and metadata fit on one baseline. Preserve this distinction before adding dividers or increasing type size.
- **Let navigation recede.** Put global destinations on the narrow rail. Put named destinations and team groups alongside it. Brighten the current destination inside a rounded neutral fill. Reserve a stronger color change for selecting records or committing work.
- **Group before drawing lines.** Use the application frame to separate navigation from content. A quiet strip identifies a list group. Inside the group, align repeated columns and leave most of the row transparent. Keep borders for controls, bounded panels and overlays with a real edge.
- **Spend color on meaning.** Workflow state uses icon geometry and hue together. Priority uses a separate glyph. A label’s small marker carries its identity. A filled accent button is appropriate in the issue composer. The page-level New issue control is quiet.
- **Keep quick edits local.** A property menu opens beside the property. A bulk selection reveals an action bar. A command palette spans multiple domains. Global search is a destination with views. Preserve these distinctions when adding a new action.



## 3. Application structure and geometry

### Desktop shell · M at 1512 × 812

| Region | Measured box or placement | Composition |
|---|---|---|
| Global navigation | x 0, width 48, full height | Workspace mark 24, 32 square destinations with 14 glyphs. First four destination centers are 38 apart vertically. Help occupies the lower edge. |
| Context navigation | x 48, width 252 | Side inset 12 leaves 228 for a link. Home and quick actions precede personal links, Workspace and Your teams. Child links indent under the team. A resize separator is exposed. |
| Main frame | x 300, y 8, 1204 × 796 | Margin top/right/bottom 8, left 0. Radius 12, 0.5 solid frame edge, clipped overflow and theme frame shadow. |
| Location bar | x 300.5, y 8.5, 1203 × 44 | Inner height 43.5 and 0.5 lower rule. Horizontal padding 8, title wrapper starts another 10 inside. Breadcrumbs and identity left, contextual actions right. |
| View band | y 52–96, 44 derived | The first 28-high tab starts at y 60.25. View links and add-view control precede the right-aligned filter, display and details actions. |
| Results | y 96 to the inner bottom | The 36-high group begins at x 308.5. The first 44-high issue begins at y 134. Its hit area spans the width. Paint is inset by 8 on each side. |

**I · Sizing rule.** When the two desktop navigation regions are present, allocate the remaining width after navigation and the right margin to the main frame. At the observed width, 1512 − 300 − 8 = 1204. Make the record title flexible and preserve the tap targets at both ends. The observed 300 is a workspace configuration, not a proven minimum. The settings route has its own 235-wide navigation and a 1269-wide main frame.

**M/O · Scrolling.** A team list exposed a vertical auto-scroll container 708 high with 1044 of content. The location heading stayed at y 22.5 after scrolling. The issue editor scrolls beneath its location bar while property controls remain available. The command list had 4350 of laid-out content within a 404-high results region. These are independent scroll areas. Sticky group behavior on every route and the underlying virtualization strategy are U.

### Width adaptations · M/O, sampled widths only

| Width × height | Observed behavior | Design consequence · I |
|---|---|---|
| 1512 × 812 | Issue editorial column 651.18 wide, properties group 379.91 wide. Project aside 400, issue-list details aside 350. Search keeps only the rail and expands main to 1456. | Use separate panel variants. Search gets its own layout. |
| 1024 × 812 | Navigation still 300. Issue main 716. Text starts at x 324.5 and spans 667. Properties move into an inline strip beneath the title. | Collapse the properties column before removing navigation when reproducing this sample. |
| 720 × 812 | Main starts at 48 and spans 672, flush top/bottom with radius 0. Issue text 624 wide. Menu opens a 330-wide drawer at x 48 over the content. The hidden nav was measured at x −346. | Keep the 48 rail. Give reading content 24 on each side. Drawer corners round only on the right. |
| 390 × 812 | Main 390 × 736. Back replaces the desktop trail. Extra views move into an overflow control. A 302 × 56 navigation pill at x 12, y 744 sits beside a standalone action. The issue ID and trailing date disappear from the sampled team row. | Preserve status, priority, title and available assignee first. Keep the final row reachable above bottom controls. |

Do not treat these sample widths as exact media queries. Narrow tests used the web layout in the same browser, without device or touch emulation.

## 4. Color and elevation

**M/D** · The table is generated from the same semantic roles as the JSON. CSS `lch()` here uses CIE LCH, D50. Preserve the numeric components, including fractional lightness. A first component of 100 or 100% is equivalent. These values cannot be pasted into `oklch()` unchanged. The separate `color(srgb …)` entries are normalized channels. Keep native CSS colors through the rendering pipeline when possible.

| Role | Light | Dark | Classic Dark |
| --- | --- | --- | --- |
| `surface.main` | `lch(97.94 0.5 282)` | `lch(5.52 0.4 272)` | `lch(12.236 2.213 272.695)` |
| `surface.sidebar` | `lch(94.44 0.5 282)` | `lch(2.595 0.4 272)` | `lch(8.986 2.213 272.695)` |
| `surface.secondary` | `lch(92.44% 0.5 282 / 1)` | `lch(7.32% 0.85 272 / 1)` | `lch(14.236% 2.713 272.695 / 1)` |
| `surface.tertiary` | `lch(90.94% 0.5 282 / 1)` | `lch(8.22% 1.3 272 / 1)` | `lch(15.236% 3.213 272.695 / 1)` |
| `surface.group` | `lch(94.44 0.5 282)` | `lch(9.232 0.85 272)` | `lch(16.361 2.713 272.695)` |
| `surface.menu` | `lch(100 0 282)` | `lch(12.72 0.85 272)` | `lch(20.236 2.713 272.695)` |
| `surface.composer` | `lch(96.5 0 282)` | `lch(6.307 0.85 272)` | `lch(13.111 2.713 272.695)` |
| `surface.composerEdge` | `lch(100 0 282)` | `lch(9.232 0.85 272)` | `lch(16.361 2.713 272.695)` |
| `surface.preferences` | `lch(94.44 0.5 282)` | `color(srgb 0.0897829 0.0910668 0.0947795)` | `color(srgb 0.142652 0.147312 0.161119)` |
| `text.primary` | `lch(9.794% 0 282 / 1)` | `lch(100% 0 272 / 1)` | `lch(100% 0 272.695 / 1)` |
| `text.secondary` | `lch(19.588% 1.25 282 / 1)` | `lch(90.451% 1.2 272 / 1)` | `lch(91.224% 2.106 272.695 / 1)` |
| `text.muted` | `lch(39.176% 1.25 282 / 1)` | `lch(61.803% 1.2 272 / 1)` | `lch(64.894% 2.106 272.695 / 1)` |
| `text.faint` | `lch(64.64% 1.25 282 / 1)` | `lch(36.975% 1.2 272 / 1)` | `lch(42.076% 2.106 272.695 / 1)` |
| `text.menu` | `lch(20 1 282)` | `lch(91.178 1.425 272)` | `lch(92.024 2.356 272.695)` |
| `text.menuSelected` | `lch(10 0 282)` | `lch(100 0 272)` | `lch(100 0 272.695)` |
| `text.shortcut` | `lch(40 1 282)` | `lch(64.714 1.425 272)` | `lch(68.094 2.356 272.695)` |
| `text.navIconInactive` | `lch(37.776 1.25 282)` | `lch(60.621 1.2 272)` | `lch(63.594 2.106 272.695)` |
| `text.navIconCurrent` | `lch(18.888 1.25 282)` | `lch(90.155 1.2 272)` | `lch(90.899 2.106 272.695)` |
| `text.issueId` | `lch(39.176 1.25 282)` | `lch(61.803 1.2 272)` | `lch(64.894 2.106 272.695)` |
| `text.badge` | `lch(39.176 1.25 282)` | `lch(61.803 1.2 272)` | `lch(64.894 2.106 272.695)` |
| `text.composerBody` | `lch(20 1 282)` | `lch(90.826 1.425 272)` | `lch(91.636 2.356 272.695)` |
| `border.frame` | `lch(89.84 0 282)` | `lch(13.08 1.48 272)` | `lch(20.636 3.413 272.695)` |
| `border.headerSeparator` | `lch(89.84 0 282)` | `lch(13.08 1.48 272)` | `lch(20.636 3.413 272.695)` |
| `border.primary` | `lch(95.24% 0 282 / 1)` | `lch(9.84% 1.48 272 / 1)` | `lch(17.036% 3.413 272.695 / 1)` |
| `border.secondary` | `lch(88.49% 0 282 / 1)` | `lch(14.16% 1.48 272 / 1)` | `lch(21.836% 3.413 272.695 / 1)` |
| `border.tertiary` | `lch(84.44% 0 282 / 1)` | `lch(16.32% 1.48 272 / 1)` | `lch(24.236% 3.413 272.695 / 1)` |
| `border.menu` | `lch(91.9 0 282)` | `lch(25.68 1.93 272)` | `lch(34.636 3.913 272.695)` |
| `border.badge` | `lch(84.44 0 282)` | `lch(16.32 1.48 272)` | `lch(24.236 3.413 272.695)` |
| `border.checkbox` | `lch(52.04 0 282)` | `lch(48.72 1.48 272)` | `lch(60.236 3.413 272.695)` |
| `action.primary` | `lch(53 52.26 286.91)` | `lch(47.918 59.303 288.421)` | `lch(47.918 59.303 288.421)` |
| `action.onPrimary` | `lch(100 5 286.91)` | `lch(100 5 288.421)` | `lch(100 5 288.421)` |
| `action.primaryHover` | `lch(47 50.26 286.91)` | `lch(52.418 61.103 288.421)` | `lch(52.918 61.303 288.421)` |
| `action.focusRingDeclared` | `#6d78d5` | `#5e69d1` | `#5e69d1` |
| `action.iconButton` | `lch(99.997 0.5 282)` | `lch(10.149 0.689 272)` | `lch(17.379 2.534 272.695)` |
| `action.composerProperty` | `lch(100 0 282)` | `lch(17.574 1.589 272)` | `lch(25.629 3.534 272.695)` |
| `action.teamDisabledFill` | `lch(100 0 282)` | `lch(17.574 1.589 272)` | `lch(25.629 3.534 272.695)` |
| `action.teamDisabledText` | `lch(40 1 282)` | `lch(64.805 1.65 272)` | `lch(68.194 2.606 272.695)` |
| `action.switchOn` | `lch(53 52.26 286.91)` | `lch(47.918 59.303 288.421)` | `lch(47.918 59.303 288.421)` |
| `action.switchOff` | `lch(82.484 0.054 281.837)` | `lch(48.296 1.13 271.996)` | `lch(50.278 2.182 272.673)` |
| `selection.navigation` | `lch(89.54 0.5 282)` | `lch(13.845 1.3 272)` | `lch(21.486 3.213 272.695)` |
| `selection.tab` | `lch(93.483 0.5 282)` | `lch(16.706 0.979 272)` | `lch(24.664 2.855 272.695)` |
| `selection.tabRest` | `lch(99.997 0.5 282)` | `lch(10.149 0.593 272)` | `lch(17.379 2.427 272.695)` |
| `selection.rowHover` | `lch(94.44 0.5 282)` | `lch(9.345 0.85 272)` | `lch(16.486 2.713 272.695)` |
| `selection.rowChecked` | `lch(92.254 5.903 282.518)` | `lch(12.141 17.792 286.445)` | `lch(16.811 15.897 284.723)` |
| `issueStatus.backlog` | `lch(67.969 3.577 260.65)` | `rgb(190, 194, 200)` | `rgb(190, 194, 200)` |
| `issueStatus.todo` | `lch(67.969 0 139.088)` | `rgb(226, 226, 226)` | `rgb(226, 226, 226)` |
| `issueStatus.inProgress` | `lch(80 90 85)` | `lch(80 90 85)` | `lch(80 90 85)` |
| `issueStatus.done` | `lch(48 59.31 288.43)` | `lch(48 59.31 288.43)` | `lch(48 59.31 288.43)` |
| `issueStatus.canceled` | `rgb(149, 162, 179)` | `rgb(149, 162, 179)` | `rgb(149, 162, 179)` |
| `issueStatus.duplicate` | `rgb(149, 162, 179)` | `rgb(149, 162, 179)` | `rgb(149, 162, 179)` |
| `priority.high` | `lch(39.176 1.25 282)` | `lch(61.803 1.2 272)` | `lch(64.894 2.106 272.695)` |

**Reading the palette.** Dark has a lower-lightness and less chromatic main surface than Classic Dark. Light uses a darker primary hover, while both dark presets raise its lightness by different amounts. Light and Dark differ in focus declarations. Classic Dark and Dark share a resting primary button but diverge on hover. The issue Done fill differs slightly from the dark primary fill. Never derive workflow colors from the button.

**Shared by observation** · The sampled workflow’s In Progress, Done, Canceled and Duplicate fills match across the three configurations. Backlog and Todo change in Light. These are workspace data, so keep the role keys independently overridable. The project workflow has a separate palette in `darkOnly.projectStatusStroke`. Project health and completion are independent from workflow status. Green On track was visible beside a Backlog project at 0%.

**Contrast guidance · I.** Keep essential information in primary or secondary text. Reserve muted ink for supporting detail and use a redundant icon or text label for colored status. Faint ink is particularly weak on the frame. Check each foreground against its actual composited background, including muted text on selection and disabled opacity. This research makes no accessibility conformance claim.

**Elevation · M.** Resolve `shadow.frame`, `shadow.menu`, `shadow.composer` and `shadow.viewTabSelectedAfter` independently. The selected tab’s hairline lives on a pseudo-element. The Dark tooltip and status menu have the same measured fill and edge but different shadow stacks. The command menu and composer had matching Dark shadows, different inner fills, and different radii. Preserve shadow order and alpha from the JSON. No generic opacity for a modal scrim was verified.

## 5. Type hierarchy

The declared primary family is **Inter Variable**. The regular stack continues through SF Pro Display, Apple and system families, Segoe UI, Roboto and further fallbacks recorded verbatim in `shared.font.sans`. The monospace declaration begins with Berkeley Mono. The sampled issue identifier is proportional. Font declarations do not establish which binary supplied every glyph.

Root 16 px. The declared ladder converts to 11, 12, 13, 15, 18, 20, 24 and 36 px. The largest declarations are not evidence of large headings on these screens. Weight 450 matters in ordinary reading and secondary labels. Keep true variable weights if available. A computed line height of `normal` stays font-dependent. A 15.5 px text rectangle does not establish a 15.5 px line-height rule.

| Role | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- |
| `location` | 13px | 500 | normal | normal |
| `navigation` | 13px | 500 | normal | normal |
| `navigationSection` | 12px | 500 | normal | normal |
| `viewTab` | 12px | 500 | normal | normal |
| `issueTitle` | 24px | 600 | 32px | -0.16px |
| `projectTitle` | 24px | 600 | 32px | -0.16px |
| `settingsTitle` | 24px | 500 | 32px | -0.16px |
| `composerTitle` | 18px | 600 | 24px | -0.12px |
| `body` | 15px | 450 | 24px | -0.1px |
| `activityHeading` | 15px | 600 | 23px | normal |
| `milestoneTitle` | 15px | 600 | 23px | -0.1px |
| `issueRow` | 13px | 500 | normal | normal |
| `issueId` | 13px | 450 | normal | -0.26px |
| `metadata` | 12px | 450 | normal | normal |
| `activityTime` | 12px | 450 | 16.8px | normal |
| `menuItem` | 13px | 450 | normal | normal |
| `shortcut` | 11px | 500 | 12.1px | normal |
| `tooltip` | 11px | 450 | 16.5px | normal |
| `commandItem` | 13px | 450 | 15.6px | normal |
| `search` | 13px | 450 | 22px | normal |
| `formInput` | 13px | 400 | normal | normal |
| `primaryButton` | 12px | 500 | normal | normal |
| `calendarMonth` | 11px | 500 | normal | normal |
| `settingsSection` | 15px | 500 | 23px | normal |

**I · Choosing levels.** Use the small location heading for orientation. Reserve the 24 px semibold title for the record itself. Use 15 px body copy and a 15 px section heading when reading is the task. For scanning, choose the 13 px issue row and 12 px metadata. Keep font roles separate even when sample metrics match. Descendant styles can supersede a heading’s inherited metrics.

## 6. Spacing, shape, icons and motion

| Measured intervals | Observed use |
|---|---|
| 2, 3, 4 | Panel tab gap, composer tab gap, title/control clusters |
| 6, 8 | Property icon gap, row and frame insets, tab gap |
| 10, 12, 14 | View tab horizontal padding, navigation inset, menu leading padding |
| 16, 24, 32, 48 | Settings row padding, narrow reading inset, field reservation for a leading search icon, project overview content inset from the inner frame |

This is a reconstruction of repeated intervals. Avoid rounding everything to a four-pixel multiple. Measured radii include 3 on the row checkbox, 8 on navigation items and menu tips, 10 on settings groups and comments, 12 on the main frame and menus, 21 on the composer, 48 on the list badge and 9999 on pill controls. A 0.5 CSS px edge was measured at device pixel ratio 2. Rasterization at other pixel ratios needs checking.

**Iconography · M/O.** Use compact aligned vector shapes. The rail and toolbar have 14 px glyphs inside larger targets. A sampled rail outline and project status icon had 1.5 px strokes. Other icons use filled paths with no stroke. The priority image is 16 square, the status glyph 14, the row avatar 18, and the label dot 9 inside a 14 slot. A 10 px chevron accompanies the 24 px workspace mark. Keep glyphs centered within controls, inherit local text or muted icon color where measured, and reserve independent color for status, labels and identity. Icon paths and a universal stroke grid are outside the evidence.

**Motion · D/M.** Quick, regular and slow declarations are 100, 250 and 350 ms. Highlight declarations are 0 ms in and 150 ms out. The actual primary action and view pills transition border, background, color and opacity over 150 ms. The frame transitions shadow over 100 ms. The switch track uses 150 ms ease-out, while thumb edges move over 100 ms with a directional 50 ms delay. No full keyframe sequence, loading skeleton timing or global easing rule was established.

## 7. Screen recipes

### Grouped issues

Use a location heading and New issue action. Personal views include Assigned, Created, Subscribed and Activity. Team views use Active, Backlog and All issues. Place filtering, display and details at the trailing edge. In each group put disclosure, optional state, heading and count before the add action. Keep the checkbox slot reserved when the glyph is hidden. Order the sampled issue fields as selection, priority, identifier, workflow, title, labels, avatar and creation date. A parent issue can show a sub-issue count. Preserve the group and current view when the details panel opens.

### Editable issue

The location identifies the record. Place copy and secondary actions near the top. At desktop width the readable text begins at x 373.8, the title at y 112.25 and the first body paragraph at y 168.25. Render the title and description as editable textboxes with paragraph children. The description editor has 14 horizontal padding that extends beyond the aligned text. Follow with reactions, attachments, sub-issues, Activity and the comment composer. Put build controls, properties, labels and project association in the side region. Treat priority, status and assignee as separate controls. For smaller widths use the inline property treatment in §3.

### Projects and planning

At desktop width, organize project columns as Name, Health, Priority, Lead, Target date, Issues and Status. Keep Name flexible. Separate the health update age from completion percentage. The display menu exposes List, Board and Timeline. A board column contains linked cards with status-related actions, summary, milestone and issue count. The Year timeline has a chronological header, Today and zoom actions, project identity on the left and a horizontal time area. Its scoped row and bar declarations were 72 and 24. A project without a target did not establish the length or color rules for a fully scheduled bar.

A project has Overview, Activity and Issues destinations. The overview includes an icon, editable title and summary, properties, update card, description and milestones. At the sample width its 707-wide body runs from x 348.5 to 1055.5 within the left column. The update card extends 16 px beyond each edge. In the 400-wide aside organize Properties, Milestones, Progress, assignee/label breakdown and Activity. Milestone rows support disclosure, a title, target date, issue count, completion and an actions menu. Separate resources and active cycles remain U.

### Settings and discovery

Use a 640-wide group centered in the available settings area. Align the heading to the content inside the 16 px group inset. A setting has a label, optional explanation and a trailing control. The Personal Preferences overlay and full settings route use different navigation widths. The global search page replaces context navigation with search scope links. The command palette sits over the current route and groups operations by entity.

## 8. Semantic and interaction contract

**O** · A skip link precedes navigation. The rail and context navigation are separate nav elements. Main exposes a location h2. Group titles use h3 with independently styled child text. View destinations are anchors. Embedded tabs use tablist and tab roles. Rows are link-oriented, with separate buttons and native checkbox inputs. Panels expose aside or complementary regions. Menus can appear as dialog, searchbox, listbox and options. The command menu uses a combobox and listbox. Shortcut hints use kbd elements. Settings switches render as checkbox inputs. Inline editors use textbox roles.

**I** · Preserve semantic relationships without reproducing invalid nesting. Keep a distinct record link and sibling property controls so property clicks cannot open the record. Announce checked and selected state separately. Support a visible keyboard focus indicator, restore focus to the opener on dismiss, and make long lists scroll to the keyboard target. Treat keyboard hints as platform-specific. Escape dismissal was observed in multiple menus. Focus restoration, all arrow-key paths and other operating systems were not systematically tested.

## 9. Acceptance fixtures for a new screen · I

- At 1512 × 812 with the sampled navigation width, verify main starts at 300, the heading band and view band end at 96 including the outer inset, and grouped rows align across long and short titles. Check the first row at y 134 in Assigned.
- Switch between all three palettes without shifting the baseline or replacing layout tokens. Compare the selected navigation fill, selected view pill, row hover, bulk selection, composer fill and primary hover independently.
- Open the issue-list aside and verify a measured 853 px row remains in the sample. Open project details separately and preserve its 400 px width at this desktop size.
- Check keyboard focus, pointer hover, checked selection, disabled controls and local menu dismissal separately. Use the unresolved-state register before assigning an unmeasured state.
- At the three smaller width fixtures, check the adaptation in §3, reachable navigation, preserved record title and no double scrolling. Test additional widths before committing breakpoints.
- Never count a guessed fallback, an unavailable component or a screenshot-only color as a verified token.
