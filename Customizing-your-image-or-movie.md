In the future, this tool will have built-in options for all of this, but for now, you'll have to do it yourself.

**Setting map Boundaries**

*Notice: this paragraph does not apply to version 2.0.0 or higher. Change map boundaries in `RunTool.sh` instead*

Map boundaries for the movie are controlled by the `makeAnimateFromNPY.py` file, and map boundaries for the preview image are controlled by the `colorImage.py` file. By default they are set to the contiguous United States. They are changed with `plt.xlim()` and `plt.ylim()`, which take the corners of you desired map window in decimal degrees. If you change the aspect ratio (3:2 by default), you will also have to change the figure size accordingly in the `plt.figure` object


**Using custom time slices**

You may not want to view all of your data at once, since the file may be too big to display at high resolution. Just edit the .csv file that you will use to generate your image (not with Excel, please) to your desired time slice. Time is given as a unix timestamp in seconds.


**Using custom colors**
The color scheme is defined in `makeAnimateFromNPY.py` for the movie and in `colorImage.py` for the preview image in the `plt.scatter` call. By default, the movie's color scheme is set to greyscale, and the image's color scheme is set to Viridis (inverted).