## What do I need to run PLCtools?
You need a working version of the [Power Law Creep (PLC) toolbox](https://umaine.edu/mecheng/vel/software/plc_toolbox/), MATLAB R2016a or higher, the MATLAB Image Processing Toolbox, and the MATLAB Curve Fitting Toolbox.


## How do I get PLCtools on my machine?
First, download [GitHub Desktop](https://desktop.github.com/). Then, navigate to the [Code](https://github.com/NWRichmond/PLCtools) section of this repository and clone the PLCtools code to your machine using GitHub Desktop:

[[https://github.com/NWRichmond/PLCtools/blob/master/images/GitHubCloneInDesktop.png]]


## How do I get started?

Once you've cloned the repository, open the MATLAB Live script PlotPLC.mlx:

[[https://github.com/NWRichmond/PLCtools/blob/master/images/OpenPlotPLC.png]]

PlotPLC.mlx uses a combination of formatted text and code to demonstrate the commands used in PLCTools. Once you've opened PlotPLC.mlx in MATLAB, click **Run All** or (depending on your MATLAB version) **Run** in the Live Editor section. This will trigger a prompt asking you to define the location of the PLC demo data:

[[https://github.com/NWRichmond/PLCtools/blob/master/images/OpenDemoData.png]]

## Working with the PLCobject class (object-oriented programming)
The PlotPLC.mlx demo is a good first exposure to PLCTools, but in most cases, it will make sense to leverage PLCTools from a regular MATLAB (.m) file or from the MATLAB Command Window. For users coming from an imperative programming background without exposure to object-oriented programming, the following examples should help to illustrate:
1. Why PLCTools uses an object-oriented approach
2. How to access the parameters and data transformations associated with the PLCobject class

When tapping into the data produced by PLC, there are many variables which are accessible, but presenting those variables to the end user may invite confusion. Rather than using a litany of variables, the PLCobject class taps into the data produced by PLC and allows clean and simple access to the most important data and data transformations.

### Creating an instance of a PLCobject