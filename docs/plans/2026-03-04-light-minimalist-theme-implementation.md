# Light Minimalist Theme Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Transform the Switcher GNOME extension from dark mode to a clean, Raycast-inspired light theme with enhanced visual polish.

**Architecture:** This is a pure CSS styling update. The extension uses GNOME Shell's St (Shell Toolkit) widgets with CSS classes defined in `stylesheet.css`. No JavaScript changes are needed - we're only updating visual styling. The main UI is built from St.BoxLayout, St.Button, St.Label, and St.Entry widgets.

**Tech Stack:** GNOME Shell Extensions (JavaScript), St Toolkit (Clutter-based CSS), CSS3 (subset supported by GNOME Shell)

---

## Task 1: Create Backup and Test Current State

**Files:**
- Read: `stylesheet.css`
- Create: `stylesheet.css.backup`

**Step 1: Create backup of current stylesheet**

```bash
cp stylesheet.css stylesheet.css.backup
```

**Step 2: Verify the backup was created**

```bash
ls -la stylesheet.css.backup
```
Expected: File exists with same size as stylesheet.css

**Step 3: Commit backup**

```bash
git add stylesheet.css.backup
git commit -m "chore: backup original dark theme stylesheet"
```

---

## Task 2: Update Main Layout Container Styles

**Files:**
- Modify: `stylesheet.css:17-24` - `.switcher-box-layout` class

**Step 1: Update the main container background and colors**

Replace the `.switcher-box-layout` block (lines 17-24):

```css
.switcher-box-layout {
  font-weight: 500;
  color: #1F2937;
  background-color: rgba(255, 255, 255, 0.98);
  border: 1px solid #E5E7EB;
  border-radius: 12px;
  margin-top: 100px;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1),
              0 2px 4px -1px rgba(0, 0, 0, 0.06);
}
```

**Step 2: Test visually**

Reload GNOME Shell (Alt+F2, type `r`, press Enter) or log out/in:
```bash
# The changes will be visible when you trigger the extension with your hotkey
```
Expected: Main container now has white background with subtle shadow

**Step 3: Commit**

```bash
git add stylesheet.css
git commit -m "feat: update main container to light theme with shadow"
```

---

## Task 3: Update Individual Item Box Styles

**Files:**
- Modify: `stylesheet.css:5-15` - `.switcher-box` class and hover state

**Step 1: Update item box border and hover styles**

Replace `.switcher-box` and `.switcher-box:hover` (lines 5-11):

```css
.switcher-box {
  border-top: 1px solid #E5E7EB;
  transition: background-color 150ms ease-out;
}

.switcher-box:hover {
  background-color: rgba(243, 244, 246, 1);
}
```

**Step 2: Update bottom border radius**

Update `.switcher-box:last-child` (line 13-15):

```css
.switcher-box:last-child {
  border-radius: 0 0 8px 8px;
}
```

**Step 3: Test visually**

Trigger the extension and hover over items:
Expected: Smooth hover transition with light gray background

**Step 4: Commit**

```bash
git add stylesheet.css
git commit -m "feat: add hover transitions and light theme item styling"
```

---

## Task 4: Update Selected/Highlight Styles

**Files:**
- Modify: `stylesheet.css:26-33` - `.switcher-highlight` class

**Step 1: Update highlight colors for light theme**

Replace `.switcher-highlight` and `.switcher-highlight:hover` (lines 26-33):

```css
.switcher-highlight {
  color: #FFFFFF;
  background-color: #2563EB;
}

.switcher-highlight:hover {
  color: #FFFFFF;
  background-color: #1D4ED8;
}
```

**Step 2: Test visually**

Trigger the extension and navigate with arrow keys:
Expected: Selected item has blue background with white text

**Step 3: Commit**

```bash
git add stylesheet.css
git commit -m "feat: update highlight state with blue accent color"
```

---

## Task 5: Update Text Styles and Typography

**Files:**
- Modify: `stylesheet.css:1-3` - `.switcher-label, .switcher-icon` padding
- Add: New typography rules

**Step 1: Update label and icon padding with better spacing**

Replace the padding rule (lines 1-3):

```css
.switcher-label, .switcher-icon {
  padding: 12px 16px;
}
```

**Step 2: Add modern font stack**

Add after line 3 (new CSS rules):

```css
.switcher-label {
  font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI",
               "Roboto", "Cantarell", sans-serif;
  line-height: 1.5;
}
```

**Step 3: Add selected item typography**

Add after the previous rule:

```css
.switcher-highlight .switcher-label {
  font-weight: 600;
}
```

**Step 4: Test visually**

Trigger the extension:
Expected: Text has better spacing and modern font appearance

**Step 5: Commit**

```bash
git add stylesheet.css
git commit -m "feat: add modern font stack and improved typography"
```

---

## Task 6: Update Search Entry Styles

**Files:**
- Modify: `stylesheet.css:35-37` - `.switcher-entry` class

**Step 1: Update search entry styling**

Replace `.switcher-entry` (lines 35-37):

```css
.switcher-entry {
  margin: 12px;
  background-color: #F9FAFB;
  color: #1F2937;
  border-radius: 8px;
}
```

**Step 2: Test visually**

Trigger the extension and type in search:
Expected: Search input has off-white background

**Step 3: Commit**

```bash
git add stylesheet.css
git commit -m "feat: style search entry with light theme colors"
```

---

## Task 7: Update Shortcut Indicator Styles

**Files:**
- Modify: `stylesheet.css:39-43` - `.switcher-shortcut` class

**Step 1: Update shortcut styling for light theme**

Replace `.switcher-shortcut` (lines 39-43):

```css
.switcher-shortcut {
  text-align: center;
  padding-left: 16px;
  padding-right: 16px;
  color: #6B7280;
  font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI",
               "Roboto", "Cantarell", sans-serif;
}
```

**Step 2: Test visually**

If keyboard shortcuts are enabled in settings:
Expected: Shortcut text is subtle gray color

**Step 3: Commit**

```bash
git add stylesheet.css
git commit -m "feat: update shortcut indicators for light theme"
```

---

## Task 8: Final Review and Polish

**Files:**
- Review: `stylesheet.css` (complete file)
- Test: Manual testing of all states

**Step 1: Review complete stylesheet**

```bash
cat stylesheet.css
```

Verify all styles match the approved design document:
- Background: `#FFFFFF`
- Primary text: `#1F2937`
- Border: `#E5E7EB`
- Highlight: `#2563EB`
- Font stack includes "Inter"
- Box shadows present
- Transitions defined

**Step 2: Full visual test**

Test all interactive states:
1. Trigger extension (Super+W by default)
2. Type to filter results
3. Use arrow keys to navigate
4. Hover over items with mouse
5. Press Enter to select
6. Press Escape to cancel

Expected: All states work smoothly with light theme

**Step 3: Compare with design doc**

```bash
# Check against approved design
cat docs/plans/2026-03-04-light-minimalist-theme-design.md
```

Verify:
- [ ] All colors match palette
- [ ] Spacing matches specifications
- [ ] Typography is correct
- [ ] Transitions are smooth

**Step 4: Final commit**

```bash
git add stylesheet.css docs/plans/
git commit -m "docs: complete light minimalist theme implementation

Implement Raycast-inspired light theme for Switcher extension:
- Pure white background with subtle shadows
- Modern sans-serif font stack
- Improved spacing and padding
- Blue accent color for selection
- Smooth hover and selection transitions

See docs/plans/2026-03-04-light-minimalist-theme-design.md for details"
```

---

## Testing Strategy

Since this is a GNOME Shell extension with visual changes, testing is primarily visual:

1. **Reload the shell** after changes: Alt+F2 → type `r` → Enter
2. **Trigger the extension**: Press Super+W (or your configured hotkey)
3. **Test all states**:
   - Default appearance
   - Hover state (mouse over items)
   - Selected state (arrow keys)
   - With search text
   - Empty results

4. **Verify on different backgrounds**: Try with light and dark wallpapers

5. **Check accessibility**: Ensure text contrast is sufficient (WCAG AA)

## Rollback Plan

If issues occur, restore the original stylesheet:

```bash
cp stylesheet.css.backup stylesheet.css
# Reload GNOME Shell (Alt+F2, r, Enter)
```

## References

- Design document: `docs/plans/2026-03-04-light-minimalist-theme-design.md`
- GNOME Shell CSS docs: https://gjs-docs.gnome.org/st1~1.0/
- Original stylesheet: `stylesheet.css.backup`
