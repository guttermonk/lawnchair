Lawnchair v16.1.8

This release fixes folder preview apps being clipped as a folder opens
and closes.

What's new:

• Folder previews: the preview apps keep their full shape throughout the
  open and close animations. Their top and left edges were being cut
  against the folder content's own origin, which is why the fixes in
  v16.1.6 and v16.1.7 did not resolve it — those widened the clip only
  at the end of the animation, where the problem was not.
