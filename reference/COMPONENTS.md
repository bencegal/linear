# Component specifications · Linear web

> Portable reference. Screenshots are omitted. Match roles to the local product. The CSS adapter and contrast adjustments are documented in the integration guide.

[Design](DESIGN.md) · [Components](COMPONENTS.md) · [Tokens](design-tokens.json) · [Integration](../README.md)

Use the component variant that matches the task. This catalog describes the sampled web application. Dimensions are CSS px, box sizes include borders, padding follows CSS order, and type is size/weight unless line height is specified. Color names resolve under the active theme's `color`. See §7 for states and §8 for the measured Dark styles. Values without measurement support stay **U**.

**M** means measured at the sampled state, **D** declared, **O** observed, **I** proposed composition, **U** unverified. Dimensions that depend on the visible string or window are examples. Dark is the source for specialized variants unless a matched three-theme role exists. Effective color can depend on parent opacity, inherited ink or a pseudo-element.

## 1. Actions, inputs and small controls

| Variant | Anatomy and geometry · M/O | Paint and type · M |
|---|---|---|
| Primary split action | The composer group measured 112.13 × 24. Leading button 87.63 × 24 with 8 horizontal padding, trailing button 24 square with 4 horizontal padding. The remaining 0.5 is the observed separation. Round the exposed ends to 9999, square the shared edge. | 12/500, `action.primary` with `action.onPrimary`. Zero-width transparent border. Hover changes both the leading segment and the group to `action.primaryHover`. |
| Toolbar text button | New issue measured 98.29 × 28. Leading plus and label. Padding 0 10 0 8, pill corners, 0.5 transparent edge. | 12/500, muted text, transparent rest. The composer supplies the stronger action. |
| Quiet property action | Issue status 108.27 × 28, priority 66.83 × 28. Padding 0 10 0 6, column gap 6. | 13/500 secondary text, transparent, full pill, no visible border. The same property in a project aside uses 12/450 text. |
| Settings action | Customize measured 91.02 × 32, padding 0 12, 0.5 transparent edge, pill. | 13/500. Transparent fill at rest, local secondary ink. |
| Icon button | Display options 28 square with 14 glyph and 2 horizontal padding. Composer Close 24 square. Rail action 32 square with radius 8. | Toolbar uses `action.iconButton` and 0.5 transparent edge, full rounding. Close is transparent. Use the accessible action name independently of the tooltip. |
| Text input | Workspace name 256 × 32, radius 8, 6 12 padding. URL variant reserves 78 at the left for a prefix. | 13/400. Dark field and focus borders in `darkOnly.field`. Focus outline measures 1 px solid in addition to the 0.5 border. |
| Settings search | 211 × 28 on the full route, 207.5 × 28 inside Preferences. Full route padding 6 25 6 32, radius 9999. | Full route 13/500, `surface.secondary`, 0.5 border. Focus outline is separate from border and shadow. |
| Global search | 1383 × 22 editable textbox in the rail-only desktop route. Parent 1439 × 22 with 24 left and 32 right padding. The textbox adds 8 left. | 13/450, 22 line height, secondary ink, transparent. Scope links beneath it use the view-tab treatment. |
| Multiline issue editor | Textbox with editable paragraphs. Text column 651.18, description editor 679.18 with padding 10 14 16. Title text aligns with body text. | Body 15/450, line 24, tracking −0.1. Detail title 24/600, line 32, tracking −0.16. No visible box on the sampled paragraphs. A native textarea was not verified. |
| Comment composer | Empty example 667.18 × 47, padding 11 16, radius 10, 0.5 border. Avatar, editable line and paired attachment/submit controls. Submit 24 square. | Focused textbox 15/450 with line 24, no visible outline on the editable node. Dark shell has a shadow and 150 ms border-color transition. Multiline growth U. |
| Select / combobox | Font size 83.49 × 30, 1 28 1 10 padding, radius 8. A 28 px right reservation accommodates the indicator. Theme variation has 4 left padding. | 13/450, local raised fill, 0.5 transparent border. Compact disabled ordering uses 12/450 at 24 high, padding 1 18 1 8. |
| Checkbox | 12 × 12 native input with opacity 0 in a visible 14 × 14 wrapper. Radius 3, border 1, padding 2. Expanded pseudo-element hit box 30 × 44. | `border.checkbox` at rest on the hovered row. A checked Dark wrapper uses `darkOnly.fill.checkboxChecked`. The selection bar provides independent feedback. |
| Toggle | Native checkbox styled as 30 × 20 track, 3 transparent border, radius 72. Dark pseudo-element thumb 14 square, radius 9999. Horizontal offset changes by 10. | `action.switchOn` and `action.switchOff` measured in modal preferences. Full-page settings may resolve a different local shade. Disabled rules can remain on. |
| Radio button | U. No standalone radio button was identified on the inspected surfaces. | U. A checked menu option or segmented tab does not establish a native radio treatment. |

**I · Forms.** Keep a permanent visible label, tie help text to its control, and retain the same control box on focus. Support keyboard navigation and a visible focus treatment in a new implementation. The declared focus token is useful evidence but it does not prove a specific focus style for every control.

## 2. Navigation, indicators and labels

| Variant | Measurement and composition | Style |
|---|---|---|
| Rail / navigation item | 48 rail. Sample current action 32 square at x 8. Named links 228 × 28 with 0 9 0 8 padding and radius 8. Section buttons 28 high. | 13/500 links, 12/500 sections. Current background `selection.navigation`. Inactive text is scoped to the side surface. |
| View tabs | Anchor destinations, 28 high, horizontal padding 10, gap 8, radius 9999, transparent 0.5 border. Assigned measured 74.53 wide. | 12/500. Use `selection.tabRest` and `selection.tab`, muted to primary ink. Selected edge appears on ::after. |
| Panel tabs | Tablist 313 × 32 with 2 gap. Buttons 28 high with 4 12 padding. The bar radius is 5, button radius 9999. | 12/500. Dark fills are recorded as `panelTabSelected` and `panelTabRest` under `darkOnly.fill`. |
| Composer tabs | 24 high, 3 gap, padding 0 8. Selected Issue and inactive Chat were both transparent on the button element. | 12/500, line 18. Ink differs. The container and local highlights must be assessed separately. |
| List badge | 24 high, 8 horizontal padding, 48 radius, 0.5 solid `border.badge`. Bug sample 60.42 wide. 9 px colored dot inside a 14 slot. | 12/450 `text.badge` over `surface.main`. A sub-issue count used matching geometry in the project issue list. |
| Detail label | Outer 57.41 × 25, radius 30, 1 solid `border.secondary` in Dark. Inner 23 high with 8 horizontal padding. | 13/500 secondary text. The measured list variant has a different type size and edge. |
| Avatar | Issue list identity 18 square, circular wrapper with a centered SVG text element. Workspace mark measured 24 square. | Sample avatar uses white initials over lch(40 60 240). Identity-specific color, not a global action token. Font metrics for initials U. |
| Status | 14 square in issue picker and list. Project configuration icon 16 with a 1.5 stroke in sampled paths. | Use semantic `issueStatus` fills. Backlog, Todo, In Progress, Done, Canceled and Duplicate had independent labels. Canceled and Duplicate share a color. |
| Priority | 16 square image. Picker offers No priority, Urgent, High, Medium and Low with 0–4 hints in that order. | High used `priority.high`. Use the rising bars for the sampled High state. Exact colors for the other four priority icons U. |
| Project health and completion | On track button 24 high, padding 0 8, content gap 8. Completion button 28 high, padding 3 6. | Health label 12/500 with update age, percentage 12/450. Workflow, update health and percentage can all differ. |

**O · Hierarchy.** Workspace mark opens a menu with Preferences, Workspace settings and Switch workspace. Hovering the latter exposed a 211 × 163 submenu with a checked workspace and account actions. The account line was excluded from the saved evidence. The team menu includes team settings and an archive link. The sampled Leave team option was disabled.

## 3. Lists, tables, panels and cards

| Surface | Geometry and content | Behavior |
|---|---|---|
| Issue list | 36-high group, 44-high link rows. Group and row paint start 8 inside main. Radius 8. Group fill `surface.group`. The sample’s 45-wide ID slot precedes a 16-wide status slot with a 14 glyph. | Hover and bulk selection render on the link’s ::before. Keep the 44-high hit area stable. The label, avatar and creation date align at the trailing edge. Selected count and actions appear near the bottom. |
| Project table | Header band 32 derived from y 96–128. Sort buttons 24 high, horizontal padding 6 and gap 2. Linked row 48 high. Name occupied 612 in the desktop fixture. | Column ordering actions are buttons. The entire row acts as a destination with property controls. Native table markup was not established. |
| Board card | A sample 328 × 120 link inside a 330 × 128 slot. Inner padding 5 6. Container padding 0 1 8. Top row 28 high with gap 8. Radius 8. | Title 13/500. Dark surface `darkOnly.fill.projectCard` with the board shadow, no CSS border on the anchor. Height depends on the record. |
| Latest update card | Sample 739 × 266.5 around a 707-wide reading column. Padding 8 16 16. Radius 10 and 0.5 solid edge. | Heading 13/500 muted. Header action, health, attribution, update text, property changes and comment/reaction affordances. |
| Settings group | Width 640, outer corners 10. Declared row minimum 60. Measured single-line row 60, input row 64, two-line row 65. Padding 16, column gap 12, text stack gap 3. | Labels 13/500. Align the control to the trailing edge and allow copy to wrap. A group is a list of settings with section headings above. |
| Issue-list details | Aside 350 × 707.5 beginning at x 1153.5, y 96. Inner tablist starts 16.5 from the left. | Labels, Priority and Projects are peer tabs. Underlying result width contracts to 853. |
| Project details | Aside 400 × 707.5 at x 1103.5. Property name column 90. Headings are 28-high disclosure controls. | Independent sections for Properties, Milestones, Progress and Activity. Assignees and Labels switch the breakdown. |
| Navigation drawer | At 720 width, 330 × 812 panel begins at x 48. Open links are 306 wide. Radius 0 12 12 0. | Uses the main fill in Dark. The underlying 672-wide content keeps its width. Scrim alpha and complete motion curve U. |
| Planning timeline | Year view, 11/500 chronology labels, 13/500 project title and 24-high Today action with 8 horizontal padding. | Row 72 and bar 24 are scoped declarations. Horizontal scroll, zoom, property display and milestones were visible. Dragging, rescheduling and dependency editing were not exercised. |

## 4. Menus and overlays

| Surface | Box at 1512 × 812 | Anatomy |
|---|---|---|
| Workspace dropdown | 226 × 229, x 12 y 50 | 32-high options, grouped actions, shortcut hints and nested workspace selection. |
| Status / priority picker | 207 × 241.5 and 207 × 209.5 respectively | Status has a 36 px input in a 36.5 header, options 32 high, padding 0 18 0 14. Icon-to-content gap 8. Selected item carries a check. |
| Select menu | Theme listbox 202.22 × 232 | Seven 32-high options, list padding 4 0. Visible label 13/450. Preview, name and current check. Menu wrapper size independent of the trigger. |
| Context menu | 184 × 605 at x 604 y 156 after right-click at x 600 y 156 | Status, priority, assignee, due date, labels, project and more groups. 16 icons, separators and trailing kbd hints. No visible filter field in this state. |
| Due-date popover | 232 × 177.5 at x 786 y 215.5 | Nested to the right of context menu. 36-high input, Custom and relative-date choices, dates aligned at the right. No date selected. |
| Tooltip | 172.12 × 28.1 sample below Display options | Inner padding 5 8, gap 8, radius 8, border 0.5. Text 11/450 with 16.5 line and compact Shift V hint. Hovering the trigger also changes its background. |
| Command menu | 720 × 450 at x 396 y 106, radius 12 | 46-high search band containing a 40-high combobox. Results viewport 404 high, 6 side inset, 46-high rows with 12 horizontal padding and gap 8. Label 13/450, line 15.6. Category labels separate actions. |
| Create issue modal | Outer 750 × 225 at x 381 y 106. Edge 0.5 around a 749 × 224 inner surface. Radius 21. | Tab/action header 44, title 18/600 line 24, description 15/450 line 24, properties and split action 24 high. Initial focus lands in title. Height is for the empty state. |
| Personal Preferences | Inner 1019 × 568.4 at x 246.5 y 81.37. Radius 12. Left navigation 240. | A full-window dialog wrapper contains the smaller surface. Name and section selection at left, 640-wide settings group at right. |
| Confirmation dialog | U | No destructive workflow was entered to induce a confirmation. Composer and Preferences have separately measured treatments. |

**Paint contract.** The status picker uses `surface.menu`, `border.menu`, `text.menu`, `text.menuSelected`, `text.shortcut` and `shadow.menu`. Measured Dark workspace, context and due-date menus use the same fill, 12 radius and 0.5 edge. Tooltip uses its own 8 radius and shadow. Use `surface.composerEdge` around `surface.composer` with `shadow.composer`. The main dialog element can be a transparent positioning layer. Inspect the painted child before applying a style.

## 5. Interaction sequences

| Entry | Observed result | Boundary |
|---|---|---|
| Hover issue row → select checkbox | A tinted inset selection and selected-count actions appear. Escape clears selection. | No bulk action executed. The visible wrapper and bar were stronger evidence than the native checked property. |
| Click workflow glyph → inspect list → Escape | Search focus, current item check, numeric hints and workflow choices. | No record state changed. |
| Right-click issue → Due date | Both the parent menu and relative-date popover stay present. | No due date assigned. |
| Command K on this browser | Grouped command search opens over the list. | Other-platform bindings U. |
| Rail search → Escape | Search takes the full area beside the rail, then the prior issue view returns. | No query submitted or history cleared. |
| Click issue title or empty comment | A textbox receives focus. | No typed text, persistence or autosave test. |
| Display → Timeline → Board → List | Project content changes in place. The original List view was restored. | Shared defaults were untouched. |

Additional observed hints include S for status, P for priority, A for assignee, Shift D for due date, L for labels, Shift P for project, Shift V for display, G then S for preferences and G then K for workspace settings. These are visible labels. They were not all executed.

## 6. Applying the evidence

**I** · Preserve the trigger’s dimensions through state changes. Change foreground, fill, outline or opacity independently. Use a visible keyboard focus treatment on all interactive elements. For a disabled control, retain its current value and distinct disabled semantics. Support keyboard dismissal and return focus to the previous context. Keep an option’s checked state separate from keyboard highlight. Preserve button labels when switching from text to icon-only presentation through accessible names.

For an unverified state, use a separately approved product decision or collect the matching evidence. Never silently assign pressed colors from hover, use a checked option as a radio measurement, or apply the Dark command shadow to Light by analogy.

## 7. State evidence matrix

**U** means the state or its styling was not established. **—** means no independent state applies to that sampled element. **Active** means transient press, distinct from an open menu or persistent selection. No reliable pointer-down frame was captured. A focus entry that says “target” verifies where focus landed, without claiming ring geometry. No controlled loading transition was induced.

| Component | Hover | Active | Focus | Disabled | Selected / open |
|---|---|---|---|---|---|
| Primary button | M primaryHover, all themes | U | U | U | — |
| Property button | U | U | U | M composer team opacity .6 | O opens property picker |
| Icon button | M Dark toolbarHover and tooltip | U | U | M Add dependency .6 | O expanded Display |
| Text input | U | U | M Dark 1 px outline | U | U text selection |
| Search input | U | U | M settings outline, O global target | U | O scoped results page |
| Multiline editor | U | U | O title and comment target | U | U |
| Dropdown | O workspace submenu | U | O filter target | O Leave team | O checked workspace |
| Select menu | U | U | O combobox target | M compact ordering .5 | O selected check, M 32-high options |
| Checkbox | O appears on hover | U | O native input target | U | M checked wrapper and selection bar |
| Radio | U | U | U | U | U |
| Toggle | U | U | U | M cycle rules .5 | M on/off track and thumb |
| View tabs | U | U | O current link target | U | M tab fill and edge |
| Embedded tabs | U | U | O Timeline target | U | M panel tab fill, composer ink |
| Badge | U | U | U | U | O selected display chips are a separate variant |
| Avatar | U | U | U | U | — |
| Tooltip | O shown by trigger hover | — | U trigger focus behavior | — | O below trigger |
| Modal | — | — | O title target | O disabled team child | M open geometry |
| Drawer | — | — | U | — | M offscreen and open positions |
| Card | U | U | U | U | U |
| Table | U | U | U | U | U row selection |
| List | M rowHover | U | O checkbox target | U | M rowChecked |
| Navigation | U | U | U | O Favorites section | M current item |
| Command menu | U | U | O expanded combobox | U | O initial highlighted action |
| Context menu | O nested item | U | O filter target | U | M nested date picker |
| Status | U | U | O search target | U | O checked option and checkmark |
| Priority | U | U | O search target | U | O High checked |
| Side panel | U | U | U | O disabled action | M selected tab and open geometry |
| Confirmation | U | U | U | U | U |

## 8. Measured Dark variant ledger

The following readings preserve local differences that the semantic palette alone cannot express. Each row describes one measured element. A transparent layer can have an opaque parent or pseudo-element. A zero border width is shown as none. The text style belongs to that element, so use the child label reading for child text. Inherited foreground on a wrapper may differ from the visible glyph. Widths containing labels are examples.

| Element | W × H | Padding | Radius | Border | Fill | Ink | Opacity |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Navigation link | 228 × 28 | 0 9 0 8 | 8 | none | transparent | lch(60.621 1.2 272) | 1 |
| Section label | 65.01 × 14.5 | 0 | 0 | none | transparent | lch(60.621 1.2 272) | 1 |
| Current view | 74.53 × 28 | 0 10 | 9999 | 0.5 solid transparent | lch(16.706 0.979 272) | lch(100 0 272) | 1 |
| Resting view | 66.63 × 28 | 0 10 | 9999 | 0.5 solid transparent | lch(10.149 0.593 272) | lch(61.803 1.2 272) | 1 |
| Toolbar action | 98.29 × 28 | 0 10 0 8 | 9999 | 0.5 solid transparent | transparent | lch(61.803 1.2 272) | 1 |
| Display rest | 28 × 28 | 0 2 | 9999 | 0.5 solid transparent | lch(10.149 0.689 272) | lch(90.451 1.2 272) | 1 |
| Display hover | 28 × 28 | 0 2 | 9999 | 0.5 solid transparent | lch(14.777 1.075 272) | lch(90.451 1.2 272) | 1 |
| Primary rest | 87.63 × 24 | 0 8 | 9999 0 0 9999 | none | lch(47.918 59.303 288.421) | lch(100 5 288.421) | 1 |
| Primary hover | 87.63 × 24 | 0 8 | 9999 0 0 9999 | none | lch(52.418 61.103 288.421) | lch(100 5 288.421) | 1 |
| Team disabled | 51.2 × 24 | 0 8 0 5 | 9999 | 0.5 solid transparent | lch(17.574 1.589 272) | lch(64.805 1.65 272) | 0.6 |
| Composer status | 78.77 × 24 | 0 8 0 6 | 9999 | 0.5 solid transparent | lch(17.574 1.589 272) | lch(64.805 1.65 272) | 1 |
| Composer tab current | 66.47 × 24 | 0 8 | 9999 | none | transparent | lch(90.826 1.425 272) | 1 |
| Composer tab idle | 62.92 × 24 | 0 8 | 9999 | none | transparent | lch(63.304 1.425 272) | 1 |
| Settings action | 91.02 × 32 | 0 12 | 9999 | 0.5 solid transparent | transparent | lch(90.826 1.425 272) | 1 |
| Text input | 256 × 32 | 6 12 | 8 | 0.5 solid lch(30.833 1.93 272) | lch(9.232 0.85 272) | lch(100 0 272) | 1 |
| Text input focused | 256 × 32 | 6 12 | 8 | 0.5 solid lch(28.032 6.93 272) | lch(9.232 0.85 272) | lch(100 0 272) | 1 |
| Prefixed field | 256 × 32 | 6 12 6 78 | 8 | 0.5 solid lch(30.833 1.93 272) | lch(9.232 0.85 272) | lch(100 0 272) | 1 |
| Search field | 211 × 28 | 6 25 6 32 | 9999 | 0.5 solid lch(18.48 1.48 272) | lch(7.32 0.85 272) | lch(100 0 272) | 1 |
| Select trigger | 83.49 × 30 | 1 28 1 10 | 8 | 0.5 solid transparent | lch(13.861 1.139 272) | lch(90.826 1.425 272) | 1 |
| Disabled ordering | 117 × 24 | 1 18 1 8 | 8 | 0.5 solid transparent | lch(17.349 1.139 272) | lch(91.178 1.425 272) | 0.5 |
| Display chip on | 53.48 × 24 | 0 8 | 9999 | 0.5 solid transparent | lch(25.834 1.525 272) | lch(100 0 272) | 1 |
| Display chip off | 72.99 × 24 | 0 8 | 9999 | 0.5 solid transparent | lch(17.349 1.043 272) | lch(64.714 1.425 272) | 1 |
| Switch on | 30 × 20 | 0 | 72 | 3 solid transparent | lch(47.918 59.303 288.421) | rgb(255, 255, 255) | 1 |
| Switch off | 30 × 20 | 0 | 72 | 3 solid transparent | lch(48.296 1.13 271.996) | rgb(255, 255, 255) | 1 |
| Issue status action | 108.27 × 28 | 0 10 0 6 | 9999 | none | transparent | lch(90.451 1.2 272) | 1 |
| List badge | 60.42 × 24 | 0 8 | 48 | 0.5 solid lch(16.32 1.48 272) | lch(5.52 0.4 272) | lch(100 0 272) | 1 |
| Detail label | 57.41 × 25 | 0 | 30 | 1 solid lch(14.16 1.48 272) | lch(5.52 0.4 272) | lch(100 0 272) | 1 |
| Group strip | 1187 × 36 | 0 8 0 0 | 8 | none | lch(9.232 0.85 272) | lch(100 0 272) | 1 |
| Panel tabs | 313 × 32 | 0 | 5 | none | lch(9.232 0.85 272) | lch(100 0 272) | 1 |
| Panel current tab | 94.53 × 28 | 4 12 | 9999 | 0.5 solid transparent | lch(20.418 1.429 272) | lch(100 0 272) | 1 |
| Panel idle tab | 98.69 × 28 | 4 12 | 9999 | 0.5 solid transparent | lch(13.861 1.043 272) | lch(63.304 1.425 272) | 1 |
| Project health label | 73.4 × 14.5 | 0 | 0 | none | transparent | lch(67.2 64.37 141.95) | 1 |
| Project card | 328 × 120 | 0 | 8 | none | lch(9.232 0.85 272) | lch(100 0 272) | 1 |
| Update card | 739 × 266.5 | 8 16 16 | 10 | 0.5 solid lch(27.12 1.48 272) | lch(5.52 0.4 272) | lch(100 0 272) | 1 |
| Comment shell | 667.18 × 47 | 11 16 | 10 | 0.5 solid lch(22.193 1.93 272) | lch(9.232 0.85 272) | lch(100 0 272) | 1 |
| Comment submit | 24 × 24 | 0 | 12 | 0.5 solid transparent | lch(13.861 1.139 272) | lch(90.826 1.425 272) | 1 |
| Status menu | 207 × 241.5 | 0 | 12 | 0.5 solid lch(25.68 1.93 272) | lch(12.72 0.85 272) | lch(91.178 1.425 272) | 1 |
| Status input | 148 × 36 | 10 0 9 | 0 | none | transparent | lch(91.178 1.425 272) | 1 |
| Option | 206 × 32 | 0 18 0 14 | 0 | none | transparent | lch(91.178 1.425 272) | 1 |
| Selected option | 206 × 32 | 0 18 0 14 | 0 | none | transparent | lch(100 0 272) | 1 |
| Option label | 31.08 × 15.5 | 0 | 0 | none | transparent | lch(91.178 1.425 272) | 1 |
| Shortcut key | 7.13 × 12.1 | 0 | 0 | none | transparent | lch(64.714 1.425 272) | 1 |
| Tooltip | 172.12 × 28.1 | 0 | 8 | 0.5 solid lch(25.68 1.93 272) | lch(12.72 0.85 272) | rgb(255, 255, 255) | 1 |
| Tooltip label | 111.12 × 16.5 | 0 | 0 | none | transparent | lch(91.178 1.425 272) | 1 |
| Command surface | 720 × 450 | 0 | 12 | 0.5 solid lch(25.68 1.93 272) | lch(12.72 0.85 272) | lch(91.178 1.425 272) | 1 |
| Command query | 708 × 40 | 11 12 | 12 | none | transparent | lch(91.178 1.425 272) | 1 |
| Command label | 128.8 × 15.59 | 0 | 0 | none | transparent | lch(91.178 1.425 272) | 1 |
| Composer content | 749 × 224 | 0 | 21 | none | lch(6.307 0.85 272) | lch(90.826 1.425 272) | 1 |
| Preferences | 1019 × 568.4 | 0 | 12 | none | color(srgb 0.0897829 0.0910668 0.0947795) | rgb(255, 255, 255) | 1 |
| Drawer | 330 × 812 | 0 | 0 12 12 0 | none | lch(5.52 0.4 272) | lch(100 0 272) | 1 |
| Bottom nav | 302 × 56 | 0 | 28 | 0.5 solid lch(22.193 1.93 272) | color(srgb 0.100272 0.101784 0.106157 / 0.8) | lch(100 0 272) | 1 |
