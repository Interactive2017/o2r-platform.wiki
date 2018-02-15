 User guide
for
Interactive Visualisations
Study Project: Interactive Geoscientific Papers
o2r Opening Reproducible Research


General Description of the project
The o2R project focuses on providing access to data along with research papers so that the results can be reproduced in the future. The o2R platform provides the necessary infrastructure for doing so. This platform is extended to support comparison between results reproduced using the initial parameters used by the authors and those obtained by altering the values of those parameters using interactive elements such as sliders. Comparisons are currently supported for results in the form of time-series and maps. The compared plots and maps can then be visualized with the help of intuitive and interactive figures.


For authors
Outline of steps:
Uploading the Executable Research Compendium (ERC) to the o2R platform, save it and note down the ERC ID that is generated automatically.
Switch over to the RStudio Server interface and create the R package with the name as observed in the previous step (the ERC ID).
In the o2R platform, edit the UI bindings to reflect the functions in the package

A. Upload process:
Sign in on the platform
On the main page, upload a new ERC
To create the ERC for the o2R platform, please follow the instructions on the o2R platform website: http://o2r.info/erc-spec/user-guide/creation/.
Add usual metadata (“Required”, “Optional”, “Spacetime” tabs) and click “SAVE”
In the UI Bindings tab you can add a figure that shall allow interaction: 
Before you can add the metadata for the figure you need to upload an R package containing the figure code to rstudio (endpoint /rstudio, login username: ocpu, password: ocpu):
Create and install a R package - see details in section (2) B (Install a R package in the RStudio server interface) below
In the UI Bindings: 
Add figure metadata: 
Set a title, select the figure type (map or time-series), set the figure endpoint (name of the function of the R package uploaded to rstudio), x-axis-label, y-axis-label, x-axis-parameter (parameter name in script), y-axis-parameter (parameter name in script) (see Figure 1)


Fig. 1: Add figure metadata in UI Bindings
Add widget (e.g. a slider that allows the user to manipulate the figure) metadata: 
Default Value (that will be shown when entering the page), Min Value (lowest value allowed), Max Value (highest value allowed), Param Name (parameter name), Widget Type (slider is the only supported type at the moment), Widget Steps Size, Widget description (will be shown to the reader) (see Figure 2)
You can add more widgets using the “+” button (see Figure 2)

Fig. 2: Add metadata to create a widget that will be used to manipulate the figure
Click “ADD FIGURE TO BINDINGS” 
Click “UPDATE” 
If you want, you can add another figure performing the same steps again

B. Install a R package in the RStudio server interface:
In this user guide, it is assumed that the author already has a running R script giving the required output for the ERC.
The author has to create a new package (name has to be the ERC Id):
In the RStudio Server interface create a new blank R package (File > New Project > New Directory > R Package) as shown in Fig. 3A.
While creating the package, put the name of the package to be the ERC ID that was noted in the UI Bindings tab on the o2R platform (Fig. 3B)


Fig. 3A: Create a new package in RStudio

Fig. 3B: Naming the R package

Once the blank R package is created, go to the “Files” pane and navigate to the folder named “R” and open the file “hello.R”, if not open already
Copy the contents of the script over to “hello.R” and make suitable changes as required (some of them mentioned below). For more information on creating R packages and usual conventions please go through the tutorial by Hadley Wickham: http://r-pkgs.had.co.nz/ which is endorsed by RStudio. The official RStudio package development cheatsheet can be found here: https://github.com/rstudio/cheatsheets/raw/master/package-development.pdf
All the code that is required to be used to generate one output must be contained in a single function. This function should take as an argument the parameter that the user would change to obtain different outputs. The function should return the object which represents the required output. Note down the name of the function that is used.
In the R script inside the new package, if there are external dependencies, the library() function should not be used. Instead, use the function requireNamespace(). The prototype for this function is:  requireNamespace("x", quietly = TRUE), where “x” is the name of the external package.
Navigate to the root folder of the package and open the file “NAMESPACE”. In this file, use the function import() to list external packages used on separate lines. The prototype of this function is import(package_name) where package_name is the name of the external dependency. The function defined in the R script has to be exported too. For this, use the function export() according to the following prototype: export(function_name) where function_name is the name of the defined function.
If there are some extra resources or data files required for the script to function it should be uploaded in a directory named “inst” which is to be placed in the root directory of the package. To do this, create a ZIP file on the local machine with all the required data files in it and name it “inst.zip”. Once in the root directory of the package upload the zip file and RStudio should extract its contents and put them in a directory named “inst” automatically. In order to access these files from the R script in the folder “R”, the system.file() function may be used in the following manner: system.file(“data_file_name”, package = “ERC_ID”). The argument package takes the name of the package as the value which in this case is the same as the ERC ID.
Some useful points to keep in mind (see Fig. 4):
Required resources and data files for generating the output in the directory “inst” are to be referenced using a local path relative to the folder “inst”. Absolute paths to files should not be used. Thus, for example, if there is a need to access a data file “data.csv” in the directory “inst”, its path should be given as “data.csv” only in the R script and not “../inst/data.csv”.
It is a good practice to fill up the file “DESCRIPTION” with metadata related to the R package such as package version, author, description, license etc.

Fig. 4: OpenCPU RStudio environment
The author has to install the created R package
In order to install the R package, click on the “Install & Reload” (Fig. 4) button in the “Build” pane or from the “Build” menu option.


For readers:

Interact with visualisations:
On the o2r platform: Go to the paper page of the paper you would like to examine
On the right part of the screen select the tab “MANIPULATE” (see Figure 5)
Use the slider to set parameter value(s) that shall be used to recompute the visualisation
Press “RUN WITH NEW PARAMETER(S)” to recompute the visualisation and show the result (this might take some time as the visualisation needs to be computed before it can be shown)
Depending on the figure type you can select different visualisation types for comparison using the corresponding circular buttons on the right
Timeseries:
Side-By-Side: The original time-series and the changed will be shown in two graphs next to each other
Combined: The original and changed time-series will be shown together in one graph
Maps:
Side-By-Side: The original and changed map will be shown next to each other (see Figure 5)
Overlay: The original and changed map will be shown in top of each other. You can use a slider to expand or shorten the map shown at the top so that you are able to compare the maps. 
Peephole: The original map is shown completely while the changed map is only partly visible in a rectangular window laid on top of the original map. You move the window over the map using your mouse. The border colour of the map indicates how much difference is between the original and changed map in the movable window. COLOURS?
You can switch between different figures clicking on the corresponding figure tab (underneath the main tab bar containing the “MANIPULATE” button)
If you want to download the manipulated figure click “DOWNLOAD”. A download of the time-series or map images and a text file containing info about the parameters used will be provided. 

Fig 5: Manipulate tab providing the comparison user interface
