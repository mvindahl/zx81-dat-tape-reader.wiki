# Improvement ideas
I probably won't be doing a lot of these since it's a very much a side project. Still, to give some sense of direction, here we go ...

## Functionality
- Implement support for saving directly to TZX format
- Implement defaults for zero and one bit run lengths; we have a good idea about those from the format specs

## Code & Architecture
- Split JS and CSS away from the HTML file
- Move more of the heavy lifting into the Electron part. I.e. make it possible to tweak stuff like the thresholds to get immediate feedback
- Use some kind of UI framework to make sense of UI code. React, Preact, Vue.js ... 
- Split into modules where it makes sense

## UX
- Cut out the text editor, which is mostly there because it was the quickest way to implement editing. Instead make it possible to remove incorrectly detected runs and to add short and long runs directly on the timeline. Mark a number of runs and join them. Extend duration of runs. Etc.
- Provide a good way of navigating the wav signal, probably including some thumbnail displaying the full file
- Mark areas which seem broken with alert icons or the like
- Experimental: Rescan marked area with lower threshold (wonder if it would add anything).