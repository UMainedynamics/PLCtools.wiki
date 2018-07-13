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

### Creating a PLCTools object / an instance of the PLCobject class
When in the directory where the results of a PLC run are stored (wherever the YourProjectName.mat file is saved, which should be in the 'PLCToolboxV06_64bit/Auto Saves/YourProjectName' directory), you can create a new object from the PLCobject class which will target the data at the temperature interval, stress-strain interval, and (if using 'Stress' or 'Strain' as the parameter of interest) the K-Value associated with the type of stress or strain you're interested in querying.

An important concept in Object-Oriented Programming is the idea that objects created from classes have properties (things) and methods (actions) associated with them. To get a full list of the parameters and methods native to the PLCobject class, type `doc PLCobject` in the MATLAB Command Window. But first, let's use some of the included demo data, StarTest01, as an example of how to create an object, access its properties, and then use the object's methods to access new properties. First, let's navigate to the StarTest01 directory (PLCtools/DEMO_DATA/StarTest01) where the PLC results are saved as StarTest01.mat:

[[https://github.com/NWRichmond/PLCtools/blob/master/images/StarTestCurrentFolder.png]]

From this directory, we can make a new object (let's call it "star") in which we are querying the stress field at the first temperature interval, the second stress-strain interval, and with a k-value of 10, which corresponds to the 2nd invariant of the deviatoric stress tensor.

`>> star = PLCobject('Stress',1,2,'kValue',10);`

One of the properties of objects created with the PLCobject class is a field called 'results' - these are the data associated with the parameters selected during creation of the object. Let's see what the results (in this case, the 2nd invariant of the deviatoric stress tensor) look like using dot notation, an Object-Oriented Programming convention in which properties are accessed via (`object.property`):

`>> myFig = figure;`

`>> star.plot(myFig,star.results);`

[[https://github.com/NWRichmond/PLCtools/blob/master/images/StarPlot01.png]]

Here, we use the "plot" method of the PLCobject class. The "plot" method takes a figure handle and the target data as input arguments and creates a plot of the target data, which in this case are the results stored in `star.results`. If you want to learn more about the "plot" method of the PLCobject class, you can type `doc PLCobject.plot` to see documentation and examples.

Let's take this one step further by plotting the gradient of the 2nd invariant of the deviatoric stress tensor. Our object, star, has a property called 'results_gradient' which we may assign to a new variable, grad:

`>> grad = star.results_gradient;`

There is a problem, though - `grad` is an empty array:

`>> sprintf('The variable grad is type %s with dimensions: %i by %i',class(grad),size(grad))`

`ans =`

    `'The variable grad is type double with dimensions: 0 by 0'`

To populate star.results_gradient, we must first use the `CalculateGradient` method. This is accomplished by redefining the object using the CalculateGradient method:

`>> star = star.CalculateGradient;`

Let's take another look at the variable 'grad' to determine if it's been populated with data:

`>> grad = star.results_gradient;`

`>> sprintf('The variable grad is type %s with dimensions: %i by %i',class(grad),size(grad))`

`ans =`

    `'The variable grad is type double with dimensions: 119 by 150'`

This confirms that the CalculateGradient method successfully calculated the gradient, which can now be plotted using the plot method: 

`>> myGradientFig = figure;`

`>> star.plot(myGradientFig,star.results_gradient);`

[[https://github.com/NWRichmond/PLCtools/blob/master/images/StarGradientPlot01.png]]

For more information about Object-Oriented Programming in MATLAB, see the MATLAB article [Why Use Object-Oriented Design](https://www.mathworks.com/help/matlab/matlab_oop/why-use-object-oriented-design.html).