# Steps to implement Elgato Streamdeck as a HID

Implementation of the Elgato Streamdeck is done in 3 phases:

1. Definition of a static "screen" per state
1. "Modal dialogue" for transitions
1. Dynamic updates on a "screen"

## Definition of a static "screen" per state

* Based on the defined input events per state (defined in `Event` inside the respective state class) we define a number of icons to create a screen.
* We will use icons and images as opposed to text as much as possible (to minimise the need for translation)

[ ] TODO: decision if we have a multi language screen at all.

## "Modal dialogue" for transitions

* By definition (or at least convention) a transition is short-living. As such, to indicate a transition is in progress we create a "pop up" (or modal dialogue, like a "message box" with a text (which will be i18n) that is displayed during the transition.
* Optionally, we have something like an animated frame around the dialogue.

## Dynamic updates on a "screen"

* As a last step we can implement updates (on specific unused buttons) to display dynamic content (such as clip length, number of clips, recording time, mute state, sound meter, sound meter).
* Feasibility will depend on the timing and performance of updates.

# Resources

* Various icons are avalaible for free under an acceptable license, eg.
  https://marketplace.elgato.com/product/wave-link-icons-bb33daa8-5bf0-48e8-973f-69dd566dc110
