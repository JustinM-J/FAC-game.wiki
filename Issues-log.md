Welcome to the issues log! Here are issues that need to be addressed organised by the system to which they belong:

Unit logic

- tanks are attacking instantly every time they find new target, resulting in a sequence of very fast attacks and unit deaths

Animations

- tank animations are glitching as they are called, probably due to the animation logic

Clarity

- board too cluttered after unit deaths (units should change colour and fade out)

Performance

- shadows are too much of a system hog, implement simple alpha based shape shadow beneath each unit
- iterating through every unit to find new targets in the animation function for unit logic is not very efficient, try using another function for this
- 