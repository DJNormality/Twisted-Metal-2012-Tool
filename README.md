<img width="1484" height="881" alt="msedge_OgCecQjLqh" src="https://github.com/user-attachments/assets/be691d7a-af68-44d7-9e94-f1455f6ea8c3" />

<img width="1318" height="929" alt="Noesis_pqNQPUuNuK" src="https://github.com/user-attachments/assets/bfe5d4c2-ffd7-41b0-bb43-57c256eaa346" />


TM2012 RIG TOOL
Viewer, editor and extractor for Twisted Metal (2012, PS3) models and levels.
Works offline. No install.


START
-----
Double-click TM2012_Rig_Tool.exe. The tool opens in its own window (Edge or Chrome).
It closes itself about 25 seconds after you close the window.

If Windows says "Windows protected your PC": click More info -> Run anyway
(the exe is not signed). If your antivirus blocks it, double-click
TM2012_Rig_Tool.html instead - it is the same tool.


OPEN A MODEL OR LEVEL
---------------------
Click "Open .ngp + .vram" and select the files together:
  name.ngp   model / level (required)
  name.vram  textures (needed for textures)
  name.dram + name.ptb   full-resolution "paged" textures (characters, levels)
You can also drag the files onto the view.

Controls
  Left-drag     orbit           Right/Shift-drag  pan
  Wheel         zoom            W A S D / Q E     fly (Shift = fast)
  Click         select part     F                 frame selection
  Ctrl+Z        undo            Space             play animation


EDIT AND SAVE (changes the game file)
-------------------------------------
1. Stay in "Edit file" mode. Click a part.
2. Change Position / Rotation / Scale. Drag the X/Y/Z letters to scrub values.
   Some parts can only be moved (the file stores no rotation for them).
3. Click "Save patched .ngp" -> name_patched.ngp lands in Downloads.
4. Back up the original, then rename name_patched.ngp to name.ngp.

Only the edited numbers change; the file size stays the same, so the
matching .ptr file stays valid.
Blender round trip: Export .glb -> edit in Blender -> export glTF (+Y Up)
-> "Load pose / .glb".


SKELETON AND ANIMATION
----------------------
Skeleton      shows joint slots (blue) and editable transforms (white).
Animate       keyframe preview. Move a part and a key is set automatically.
              This is a PREVIEW ONLY - the .ngp has no animation track.
              Save anim / Load anim keeps your work; "Export animated .glb"
              takes it to Blender.


EXTRACT
-------
Split package     every texture as .dds, each object/character as its own
                  .glb (characters include skeleton + skin weights), a
                  manifest, all in one .zip.
Export textures   .dds (lossless, with mipmaps), .png, or both.
Export .glb       the whole model in one file.
Batch...          do any of the above for a whole folder at once.
                  Results download as one .zip.


KNOWN LIMITS
------------
- The game's own animation clips are not decoded yet.
- Bones and textures have no original names (the files store none).
- A few small textures decode scrambled; some level/shader colours
  (e.g. one character's two-tone outfit) need shader data not yet decoded.
- Tested on: classic, suv, sweet (vehicles), arena4p (level), master
  (characters + weapons). Other files should work if they use the same
  format; the tool reports "unknown node code" if not.
- Always keep backups of original game files.
