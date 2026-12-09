Lawnchair v16.1.5

This release changes how the apps on a folder are laid out, and adds
three sliders for sizing them.

What's new:

• Folder previews: the apps shown on a folder are now laid out in a box
  sized against a home screen app rather than placed on a circle. A
  folder holding four apps draws them at the same size, and with the
  same outer extents, as one holding three, and both line up with the
  apps around them. Previously four apps were drawn smaller than three
  and sat wholly inside the folder background, while three sat too high.

• Folder preview sliders: three new sliders in Folder settings size the
  preview apps, the preview background, and the space between the apps,
  the first two as a percentage of a home screen app. The apps and
  background default to 102% and 98%, which leaves the apps sitting
  slightly proud of the background on every side. Set both to 100% to
  have everything line up flush, or lower the background to make the
  apps stand further out. Changing the spacing resizes the apps to fill
  what is left, so the outer extents stay put.

• Folder animations: opening or closing a folder holding more than four
  apps no longer pops, and a folder whose preview apps reach past its
  background no longer has their outer edges clipped on the last frames
  of a close.
