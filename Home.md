# **Welcome to the PLCtools wiki**
PLCtools is a collection of MATLAB tools which allow you to dig into the data produced by the [Power Law Creep (PLC) toolbox](https://umaine.edu/mecheng/vel/software/plc_toolbox/) to perform sophisticated visual and quantitative analysis through a [MATLAB Live](https://www.mathworks.com/help/matlab/matlab_prog/what-is-a-live-script.html) script interface.

## What can PlotPLC do that the PLC GUI cannot?

The PLC GUI is able to visualize many types of stress, strain, etc. in polyphase aggregates, but offers little flexibility in how this data is accessed by the user for post-processing calculations or custom figures. PlotPLC extends the functionality of the PLC toolbox by tapping into the data structure created by PLC toolbox. This allows the user to readily compare the results of batch PLC results, which makes sensitivity analysis a snap.

## What do I need to run PLCtools?
You need a working version of the [Power Law Creep (PLC) toolbox](https://umaine.edu/mecheng/vel/software/plc_toolbox/), MATLAB R2016a or higher, and the MATLAB Image Processing Toolbox.

## How do I get PLCtools on my machine?
First, download [GitHub Desktop](https://desktop.github.com/). Then, navigate to the [Code](https://github.com/NWRichmond/PLCtools) section of this repository and clone the PLCtools code to your machine using GitHub Desktop:

![Clone PLCtools using GitHub Desktop](https://github.com/NWRichmond/PLCtools/tree/master/images/GitHubCloneInDesktop.png)
[[https://github.com/NWRichmond/PLCtools/tree/master/images/GitHubCloneInDesktop.png|alt=Clone PLCtools using GitHub Desktop]]]

Once you've cloned the repository, open the MATLAB Live script PlotPLC.mlx:

![Open PlotPLC](https://github.com/NWRichmond/PLCtools/tree/master/images/OpenPlotPLC.png)

One of the advantages of using a MATLAB Live script is that it enables formatted text to be used to explain the code. In PlotPLC.mlx, the code is explained throughout the _Setup_ section.

## How do I get started? 

![Open Demo Data](https://github.com/NWRichmond/PLCtools/tree/master/images/OpenDemoData.png)

## What if I encounter problems with PLCtools?

Please make a submission in the [Issues](https://github.com/NWRichmond/PLCtools/issues) section of this repository.