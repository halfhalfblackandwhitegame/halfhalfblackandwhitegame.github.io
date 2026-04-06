WHERE TO PUT FILES
------------------
Put all images in THIS folder (gallery/), next to manifest.json.

Same folder as index.html on your computer:
  3dspacehalfnhalf/
    index.html
    gallery/
      manifest.json   ← you edit this list
      your images     ← you put .jpg / .png files here

HOW THE HTML FINDS THEM
-----------------------
1. Open gallery/manifest.json in a text editor.
2. "poster" = one image for the vertical sign outside by the door (filename only).
3. "files" = list of images for inside the room on the walls (each entry is filename only).

The page loads: gallery/<filename>
Example: if files has "01-room.jpg", the file must be at gallery/01-room.jpg

NAMING & ORDER (inside walls)
-----------------------------
Names are sorted alphabetically (numbers sort sensibly: 2 before 10).

Good examples:
  01-north.jpg
  02-south.png
  10-detail.jpg

Order in the JSON array does not matter — the page re-sorts by filename.
First after sorting → first wall slot, second → second slot, etc. (max 16 images).

OUTSIDE POSTER (image only)
---------------------------
Put your outside image in this folder as:  poster1.jpg
The wandering character in index.html is a blocky PS2-style urban figure (no texture). face.png is unused.
Optional standalone orbit demo: urban-npc-character.html (same art direction).
manifest.json "poster" should be:  "poster1.jpg"  (default).

Override: EXHIBITION.posterImageUrl in index.html wins over manifest.
Max size is set in index.html (posterMaxWidth / posterMaxHeight); the frame matches your image aspect ratio inside that box.

INSIDE THE ROOM
---------------
Exhibition title and text: edit EXHIBITION.info in index.html (north wall panel).

RUNNING THE SITE
----------------
Use a local server from the folder that contains index.html (e.g. python3 -m http.server).
Do not double-click index.html only — images often fail to load from file://.
