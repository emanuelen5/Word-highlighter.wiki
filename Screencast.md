For screencasting, and creating some demonstration examples I use the following programs (Windows)
* [Carnac](https://github.com/Code52/carnac/) shows keypresses
* [ScreenToGIF](https://www.screentogif.com/) records the screen. It can save directly to GIF, or to other, more compressed formats.
* ffmpeg can then be used for creating the GIF. The following command creates a GIF that is very small and good-looking for screen-casts: \
  `ffmpeg -i $input -lavfi palettegen=stats_mode=diff[pal],[0:v][pal]paletteuse=new=1:dither=bayer:bayer_scale=5 $out.gif`