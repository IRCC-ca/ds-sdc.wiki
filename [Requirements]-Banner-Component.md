## Component definition

A banner is a component that provides valuable supporting content to the user conveying a specific sentiment (warning, success, informational, etc.) and can be used in many different contexts and use cases.

## Problem

As a user, it is imperative that I am provided important, useful and insightful messages that help me complete a task or better understand content I am viewing.

##Current use cases
- Error validation for after the user submits a form. This could display a single error or display multiple errors that occurred.
- Clicking "Help" button associated to a question in a form displays a dismissable info banner in-line with the form question.
- Context-specific alerts: warnings or information or critical information
- Success validation

## Appetite

Appetite is essentially how much effort we are willing to put into this component. Appetites will be better defined once we have an established component building process

## Solution

### Content structure:

* Title
* Description (description can include links, bullets, ordered lists)
* CTA group:
* Button, link, External link



### Configurations:

**Type:** 

- Info (default)
- Warning
- Critical
- Success
- Generic

**Size:**

- Small (default)
- Large


**Dismissable:**

- True
- False (default)

## Foreseeable modifications

- Ability to add a "more info" icon to any piece of content within the banner. More info icons open a modal displaying related content

## Rabbit holes

- Limit to standard banner component and to existing use cases from the labs

## No-gos

- Accommodating any use-cases that should be handled by using a toast/snackbar component

## Questions

- Can an "edge-to-edge" version be made within the same component to handle global/persistent banner messages?
- Should we include a function for expand/collapse for longer banner messages?
- Will we require different layout options like fluid (banner width grows based on length of content it contains) and fixed (banner remains at a set fixed width)?
- Do we foresee the addition of any other content types? Images, etc.?