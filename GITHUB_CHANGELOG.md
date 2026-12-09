Lawnchair v16.1.6

This release fixes folder previews being clipped as a folder closes.

What's new:

• Folder previews: the outer corners of a folder's preview apps are no
  longer clipped on the last frames of a close. The fix in v16.1.5
  widened the folder's reveal along its edges, but the reveal clips to a
  rounded shape, so what it cut first was the corners. They are now
  measured properly, at any app size and background size.
