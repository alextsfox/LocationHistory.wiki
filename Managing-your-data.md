This tool is designed to output your data in a number of usable forms. If you followed all of the instructions on the README, you should have a collection of different files and figures output by the tool.

The .CSV files output by the tool are your raw timestamped location history, in various temporal resolutions. The option are:
* 5k: the 5k files contain only 5000 data points, and have extremely low temporal resolution, not enough to make out detail, but enough to make an image extremely quickly. Good for debugging and reference purposes.
* 15k: the 15k files have higher temporal resolution, but now enough to really show meaningful detail on an image. 15k files are good for making animated movies.
* Full: the full resolution data files are massive, depending on the size of your dataset, and are likely not suitible for making a movie using the built-in tool (because of the way matplotlib.animate works, the longer an animation is the slower is is to animate each frame. A 500k point dataset may take a week to animate). However, it's excellent for making still images, and can show extremely fine detail.
*Chunked: the full resolution data file, split into bite-size chunks. Each chunk only contain a small slice of the information, but has excellent temporal resolution suitible for making a movie.

Additionally, the tool outputs a series of figures and movies, which can be found in the `figs` of your output. 

 