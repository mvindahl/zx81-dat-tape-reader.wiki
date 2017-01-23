# Improvement ideas
I probably won't be doing a lot of these since it's a very much a side project. Still, to give some sense of direction, here we go ...

## Functionality
These should both be done
- Implement support for saving directly to TZX format
- Implement defaults for zero and one bit run lengths; we have a good idea about those from the format specs
- Provide defaults for offset and run length if unspecified, to make it easier to add bits. Details to follow ..

## Code & Architecture
- Split JS and CSS away from the HTML file
- Move more of the heavy lifting into the Electron part. I.e. make it possible to tweak stuff like the thresholds to get immediate feedback
- Use some kind of UI framework to make sense of UI code. React, Preact, Vue.js ... 
- Split into modules where it makes sense

## UX
- Provide a good way of navigating the wav signal, probably including some thumbnail displaying the full file. Mark areas which seem broken with alert icons or the like

### Various links
http://problemkaputt.de/zxdocs.txt