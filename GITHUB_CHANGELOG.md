Lawnchair v16.1.9

This release fixes folder preview apps being clipped as a folder opens
and closes.

What's new:

• Folder previews: the preview apps keep their full shape throughout the
  open and close animations. The clipping that keeps widgets inside
  their cells when "Allow overlap" is off was being applied to folders
  as well, cutting the icons against the folder's own bounds as they
  travelled out to the preview. It now applies only to the home screen,
  where widgets are, so folder animations are clean with "Allow overlap"
  left off.
