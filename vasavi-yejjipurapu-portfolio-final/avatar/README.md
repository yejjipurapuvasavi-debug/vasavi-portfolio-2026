# Avatar and photo assets

- assets/vasavi-photo.jpeg is Vasavi's professional welcome portrait.
- assets/vasavi-photo-celebration.jpeg is her second portrait. A cursor spotlight reveals it over the professional portrait in the welcome hero. Both user-supplied photos are used without changing facial proportions or generating a replacement face.
- The separate guide is a procedural Three.js character in src/main.js, made from 3D geometry. It has glasses, ponytail styling, blinking, eye tracking, head turning, idle movement, and section/project pose changes. It is not a rigged GLB/GLTF and has no true clip-based walking.
- assets/guide-avatar.jpeg is retained as the supplied illustration reference, not pasted over the visible 3D guide.

For a future rigged replacement, add a properly licensed GLB/GLTF and license, then update src/main.js to load it. Only claim gestures or clips supported by the model.
