# Light Minimalist Theme Design for Switcher

**Date:** 2026-03-04
**Status:** Approved

## Overview

Transform the Switcher GNOME extension from dark mode to a clean, Raycast-inspired light theme with enhanced visual polish including better spacing, modern typography, subtle shadows, and refined animations.

## Goals

1. Convert UI from dark theme to clean light mode
2. Achieve Raycast-like minimalist aesthetic
3. Improve visual polish (spacing, typography, shadows, transitions)
4. Maintain all existing functionality

## Color Palette

### Main Layout
- **Background:** `#FFFFFF` (pure white)
- **Border:** `#E5E7EB` (subtle light gray)
- **Shadow:** `rgba(0, 0, 0, 0.1)` for depth

### Text Colors
- **Primary text:** `#1F2937` (dark gray, almost black)
- **Secondary text:** `#6B7280` (medium gray)
- **Highlight text:** `#FFFFFF` (white)

### Interactive States
- **Hover background:** `#F3F4F6` (very light gray)
- **Selected/Highlight background:** `#2563EB` (system blue accent)
- **Selected border:** `#1D4ED8` (darker blue)

### Search Input
- **Background:** `#F9FAFB` (off-white)
- **Text:** `#1F2937`
- **Placeholder:** `#9CA3AF`

## Typography

### Font Stack
```css
font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI",
             "Roboto", "Cantarell", sans-serif;
```

### Sizes & Weights
- **Base size:** 15px (user-configurable setting still applies)
- **Labels:** Medium weight (500)
- **Selected item:** Semibold weight (600)
- **Line height:** 1.5 for readability

## Spacing & Layout

### Comfortable Spacing (Raycast-like)
- **Container padding:** 16px (increased from default)
- **Item padding:** 12px 16px (vertical, horizontal)
- **Border radius:** 12px (smooth rounded corners)
- **Gap between items:** 4px
- **Search input margin:** 12px

### Width
- **Max width:** 600px (or user setting)
- **Centered horizontally on screen**

## Visual Effects

### Shadows
```css
box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1),
            0 2px 4px -1px rgba(0, 0, 0, 0.06);
```

### Transitions
- **Hover state:** 150ms ease-out
- **Selection change:** 100ms ease-out
- **Fade out:** 350ms ease-out-quad (keep existing)

### Border Radius
- **Main container:** 12px
- **Individual items:** 8px

## Implementation Scope

### Files to Modify

1. **stylesheet.css** - Main styling updates
   - Update all color values to light theme
   - Add shadows and refined borders
   - Improve spacing through padding/margin
   - Add transition effects

2. **prefs.css** - Settings dialog styling
   - Update to match light theme if needed

### Out of Scope

- No changes to extension.js or other JS files (functionality unchanged)
- No new features added
- Keyboard shortcut indicators remain as-is (hidden by default)

## Success Criteria

- [ ] Light theme matches approved color palette
- [ ] Typography renders correctly with modern font stack
- [ ] Spacing provides comfortable, Raycast-like feel
- [ ] All interactive states (hover, selected) are visually distinct
- [ ] Extension functionality remains unchanged
- [ ] Works across different GNOME Shell versions

## References

- Current dark theme: `stylesheet.css`
- Raycast design: Clean, minimal, whitespace-focused
- GNOME Shell 49 support (declared in project)
