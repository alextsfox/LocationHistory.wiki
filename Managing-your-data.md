This tool is designed to output your data in a number of usable forms. If you followed all of the instructions on the README, you should have a collection of different files and figures output by the tool.

The .CSV files output by the tool are your raw timestamped location history, in various temporal resolutions. The option are:
* 5k: the 5k files contain only 5000 data points, and have extremely low temporal resolution, not enough to make out detail, but enough to make an image extremely quickly. Good for debugging and reference purposes.
* 15k: the 15k files have higher temporal resolution, but not enough to really show meaningful detail on an image.
* 100k: Higher resolution than 15k.
* Full: the full resolution data files are massive, depending on the size of your dataset, and you will likely need to restrict your time window if you want to make any movies. However, it's excellent for making still images, and can show extremely fine detail.

Additionally, the tool outputs a series of figures and movies, which can be found in the `figs` of your output. 

 