# 2gif
## ffmpeg GIF making script

2gif converts video files to animated GIFs. It is a convenience wrapper for ffmpeg.

### Basic usage
`2gif animation.mp4`

By default the output file will be the input filename with a `.gif` extension, in the same directory, at 15 frames per second and a maximum long edge of 480 pixels. 
In this example the output file would be named `animation.gif`.

You can specify an output filename:

`2gif input.mp4 output.gif`

You can add arguments if you wish to set explicit values for size, frames per second, or number of loops.

View options with `2gif --help` or `2gif -h`.
