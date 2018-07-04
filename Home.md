# **Welcome to the PLCtools wiki**
PLCtools is a collection of straight-forward, object-oriented MATLAB tools which allow you to dig into the results produced by the [Power Law Creep (PLC) toolbox](https://umaine.edu/mecheng/vel/software/plc_toolbox/) to perform sophisticated visual and quantitative analysis.

## What can PLCtools do that the PLC GUI cannot?

The PLC GUI is able to visualize many types of stress and strain fields in polyphase aggregates, but offers little flexibility in how this data is accessed by the user for post-processing calculations or custom figures. PLCtools extends the functionality of the PLC toolbox by tapping into the data structure created by PLC toolbox. This allows the user to readily compare the results of batch PLC results, which makes sensitivity analysis a snap.

### Example 1: Visualizing the Gradient of a Stress Field

Here, the 2nd invariant of the deviatoric stress tensor is visualized (left panel) and compared to its gradient (right panel). Notice that a line of cross section is placed across a region of interest - this will become important in Example 2. 

[[https://github.com/NWRichmond/PLCtools/blob/master/images/SampleGradientPlot.png]]

We can now zoom in on the gradient subplot and use the Data Cursor to display the 2nd invariant stress value (Pa) for any pixel of our choosing:

[[https://github.com/NWRichmond/PLCtools/blob/master/images/SampleGradientPlotDataCursor.png]]

### Example 2: 
Let's take the line of cross section from the gradient field in Example 1 and compare the stress from this example to similar polyphase aggregates as calculated in PLC (here, frequency between peaks is the changing variable):

[[https://github.com/NWRichmond/PLCtools/blob/master/images/SampleCrossSectionPlot.png]]

PLCtools gives you the flexibility to perform all sorts of calculations on your PLC results; how you visualize them is entirely up to you. MATLAB offers [rich plotting options](https://www.mathworks.com/help/matlab/creating_plots/types-of-matlab-plots.html) which allow you to visualize PLC data at publication-level quality. Examples of how to use some of PLCtools' capabilities are provided in the included [MATLAB Live](https://www.mathworks.com/help/matlab/matlab_prog/what-is-a-live-script.html) script, PlotPLC.mlx.

## What do I need to run PLCtools?
You need a working version of the [Power Law Creep (PLC) toolbox](https://umaine.edu/mecheng/vel/software/plc_toolbox/), MATLAB R2016a or higher, and the MATLAB Image Processing Toolbox.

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

## What if I encounter problems with PLCtools?

Please make a submission in the [Issues](https://github.com/NWRichmond/PLCtools/issues) section of this repository.