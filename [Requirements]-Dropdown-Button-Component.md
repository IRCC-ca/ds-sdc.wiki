## Component definition

A dropdown is a button component that can be toggled to display a menu of options for the user choose from.

## Problem

As a user, I need a visual affordance that indicates that I can open a selection of options either to begin a task flow, input a selection, apply a filter, etc.

## Appetite

Appetites will be better defined once we have an established component building process

## Solution

### Content structures:

- Text with dropdown chevron
- Icon+text with dropdown chevron

### Configurations:

**Type:** 

- Primary
- Secondary (default)
- Plain

**Size:**

- Small (default)
- Large

**Layout:**

- Fixed
- Fluid (default)

**Selected:**

- True
- False (default)

**States:**

- Default (default)
- Hover
- Active
- Focus
- Disabled (no selected version required)

**Icon:**

- True
- False (default)

## Rabbit holes

- Limit to standard dropdown and existing use-cases from the labs

## No-gos

- This excludes the flyout menu that would appear below the dropdown button
- This potentially excludes the Select form element
- We do not need a critical type for the dropdown button
- This excludes any text input or auto-complete functionality

## Questions

- Can the dropdown button have a “form” style applied and be used within a form component?