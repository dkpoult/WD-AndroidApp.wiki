# Style Guidelines

## Element Layouts
Interactable elements can be divided into three categories:
* Creational: Actions such as adding, creating, joining, linking, posting
* Functional: Actions such as sending, receiving, announcing
* Navigational: Purely switching views

These elements should be distributed as follows:
* Creational elements should be placed in a speed-dial FAB.
* Functional elements should be placed in a bread-crumb menu.
* Navigational elements depend on their context sensitivity:
    * Global: Should be placed in a hamburger menu present in all activities.
    * Local: Should appear as icon buttons on the screen.

## Activity Design:
* Creational elements can lead to either a full screen activity or dialog on a case-by-case.
* Functional should always lead to a dialog.
* Navigational should always lead to a full screen activity.

## Colour Design:
The colour palette is available at: [coming soon]

## Icons
* Hamburger menus utilise both text and icons.
* Bread-crumbs utilise only text.
* FAB utilise only icons.
* Tabbed panels use only text.

Try utilise icons as far as possible. Keep consistent between text usage and icon usage. **Maintain consistency between Android and Website buttons**.

## General Points
* Try utilise minimalist design.
    * Negative space
    * Bright colours
    * Clean divisions and lines
    * As few colours from the palette as feasible on screen at any time