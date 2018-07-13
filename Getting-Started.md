## What do I need to run PLCtools?
You need a working version of the [Power Law Creep (PLC) toolbox](https://umaine.edu/mecheng/vel/software/plc_toolbox/), MATLAB R2016a or higher, the MATLAB Image Processing Toolbox, and the MATLAB Curve Fitting Toolbox.


## How do I get PLCtools on my machine?
First, download [GitHub Desktop](https://desktop.github.com/). Then, navigate to the [Code](https://github.com/NWRichmond/PLCtools) section of this repository and clone the PLCtools code to your machine using GitHub Desktop:

[[https://github.com/NWRichmond/PLCtools/blob/master/images/GitHubCloneInDesktop.png]]

Once you've cloned the repository, open the MATLAB Live script PlotPLC.mlx:

[[https://github.com/NWRichmond/PLCtools/blob/master/images/OpenPlotPLC.png]]

One of the advantages of using a MATLAB Live script is that it enables formatted text to be used to explain the code. In PlotPLC.mlx, the code is explained throughout the **Setup** section.


## How do I get started?

Once you've opened PlotPLC.mlx in MATLAB, click **Run All** in the Live Editor section. This will trigger a prompt asking you the location of your PLC data. If you just want to become familiar with the basic features of PlotPLC, you can navigate to the **Demo Data** directory of the cloned repository and choose **Select Folder**:

[[https://github.com/NWRichmond/PLCtools/blob/master/images/OpenDemoData.png]]

Note that normally, you would select the **Auto Saves** directory where your PLC results are normally saved.