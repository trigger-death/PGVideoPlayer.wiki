# Known Bugs

Any bugs listed here are known but are difficult or impossible to solve or reproduce. If you have any information about these bugs then please report them.

* Many video codecs do not play nicely with the player and do not allow frame-by-frame navigation.
* Video playback may have lag spikes around when playback is first started. (This seems to be an issue with the media player library but it's not confirmed.)
* Volume cannot go higher than 100%. (This is a limitation of the media player library.)
* Videos with a natural size larger than 800x800 are not supported. (The tool was never designed to play videos at less than the natural size as it was designed for GameBoy Color recordings which are already very small.)
* The very last frame of the video is not always accessible from frame-by-frame navigation or even copyable.