**Customizing your image**
In the future, this tool will have built-in options for all of this, but for now, you'll have to do it yourself.

*Setting map Boundaries*

Map boundaries are controlled by the `makeAnimateFromNPY.py` file. By default they are set to the contiguous United States. They are changed with `plt.xlim()` and `plt.ylim()`, which take the corners of you desired map window in decimal degrees. If you change the aspect ratio (3:2 by default), you will also have to change the figure size accordingly in the `plt.figure` object

*Using custom time slices*

You may not want to view all of your data at once, since the file may be too big to display at high resolution. Just edit the .csv file that you will use to generate your image (not with Excel, please) to your desired time slice. Time is given as a unix timestamp in seconds.