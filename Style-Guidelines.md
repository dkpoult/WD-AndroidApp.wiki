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
Activities should be laid out to best fit their requirements and purpose. Having activities laid out in a consistent manner will improve the general user experience and help build familiarity with the interface.
* Creational elements can lead to either a full screen activity or dialog on a case-by-case.
    * Generally full screens should only be used for actions that require large amounts of screen space.
* Functional elements should always lead to a dialog screen except in extreme circumstances where the restricted screen space will be to the detriment of the user experience.
* Navigational elements should always lead to a full screen activity, regardless of the required screen space.

## Colour Design:
The colour palette is available at: [coming soon]

## Icons
Interactable elements should be consistent in their usage of icons and text for similar reasons as their layout and destinations.
* Hamburger menu items must utilise both text and icons.
* Bread-crumbs items utilise only text.
* FAB items utilise only icons.
* Tabbed panels utilise only text.

Try utilise icons as far as possible. Keep consistent between text usage and icon usage. **Maintain consistency between Android and Website buttons**.

## General Points
* Try utilise minimalist design.
    * Negative space
    * Bright colours
    * Clean divisions and lines
    * As few colours from the palette as feasible on screen at any time