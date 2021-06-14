The Trip page should use the "lazy loading" principle: the Client loads only the elements located at the screen. On scroll, the Client loads other  elements if they are not previously loaded

## Media gallery

It should be composed of the following parts:
* Main scene
* Row of previews

It should have at least the following operation modes:
* Normal Screen
* Full Screen

### Full Screen Mode
When on full screen mode, the Media gallery block should increase in size and take most of the screen space

### Dynamic effects

| Element | Trigger | Action | Platform (all if not précisé) |
| ------- | ------- | ------- | ------- |
| Preview media icon | Mouse Left-Click / Tap | Place selected media to the **Main scene** | |
| Arrow at the left/right side of the **main scene** | Mouse Left-Click | Place to the **Main scene** a media to the right, or to the left from the media currently placed there| |
| Preview media icon | Mouse Scroll to the up/down / Swipe to the left/right | Scroll the Row of previews to the left/right | |
| Preview media icon | Mouse Left-Click / Tap & Drag / Swipe to the left/right | Scroll the Row of previews to the left/right | |
| Arrow at the left/right side of the **main scene** | When extreme left/right media is placed to the **Main scene** | Disparaître | |
| Full screen mode button | Mouse Left-Click / Tap | Enter/Quit the Full screen operation mode| |

### Additional requirements
1. The Media gallery functions the same way regardless the operation mode selected
2. When a media is placed to the **Main scene**, its quality should be changed from the "preview" one, to the "real" one


### Technical requirements:
1. Images should be downloaded only in the "viewscreen"
2. Full image should be downloaded only for the first image in the gallery
3. In the "Row of previews" should be shown only preview images (not a full images)
4. In the "Row of previews" should be downloaded only "visible" images
5. Full image should be downloaded only after getting focus on it