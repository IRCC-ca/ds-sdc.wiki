## Component definition

A banner is a component that provides valuable supporting content to the user conveying a specific sentiment (warning, success, informational, etc.) and can be used in many different contexts and use cases.

## Problem

As a user, it is imperative that I am provided important, useful and insightful messages that help me complete a task or better understand content I am viewing.

## Appetite

Appetites will be better defined once we have an established component building process

## Solution

### Content structure:

* Title
* Description
* CTA group:
* Button, link, External link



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