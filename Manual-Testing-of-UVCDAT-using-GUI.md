## Manual Testing of UVCDAT using GUI

### Description
The purpose of this page is to document information about different components of UVCDAT GUI for manual testing. This page can also be used by new users as a brief guide of GUI.

### Main GUI Window Testing

#### Variables Window testing

##### Add Variable[s]
![](http://i.imgur.com/Dk6Se9j.png)
Add new variables using [+] button

##### File Tab
New window will appear, where user can select new file or load variables from existing file.

![](http://i.imgur.com/zcfyMke.png)

Try to load different variables using [Variable(s)] dropdown, check if [Load], [Load and Close], [Load As] and [Close] buttons are working as expected. Try to manipulate Dimensions and check if variables are getting created as per new dimensions.

##### TODO - ESGF Tab

![](http://i.imgur.com/TB4phim.png)

##### TODO - Open DAP Tab
Try to add, remove and open new server and check if it’s working as expected.

![](http://i.imgur.com/vPnBtBr.png)

##### Delete Variable 
![](http://i.imgur.com/MoyX3Ne.png)

Try to delete variable using **[X]** button.

##### Select All Variables
![](http://i.imgur.com/54CBM5R.png)

This button Should select all loaded variables.

##### Variable Info
![](http://i.imgur.com/kqjNLJP.png)

Select Info button and check if following window with Variable’s information opened up.

![](http://i.imgur.com/bAWKOx4.png)

##### Edit Variable Window:
![](http://i.imgur.com/ez7FrgG.png)

Select variable and click on above button or double click on variable. It should open Edit Variable window as shown. Manipulate variables and check if new values are updated

![](http://i.imgur.com/TtQsSxm.png)

##### Save Variable to NetCDF File
![](http://i.imgur.com/TtQsSxm.png)

Save variable in new netCDF file. To check if variable is saved in new [.nc] file correctly, just load the file and variable using add variables window and use that variable for plotting. It should function same as original variable.

#### Toolbar Testing
##### Add New Sheet:
![](http://i.imgur.com/NLUENkY.png)

Check if no of sheets are getting added using button provided

##### Add Cell as Row/Column:
![](http://i.imgur.com/UFcFI7g.png)

Check if no of cell rows/columns are getting added/removed correctly using editor provided 
Result: cell should be created either as new row or new column as shown below:  

![](http://i.imgur.com/ORssW8V.png)

##### Clear Cell: 

![](http://i.imgur.com/hlD1a2O.png)

This should clear selected cell as it was before plotting.

##### Export/Save Plot[s] as Image[s]: 
Try to export plot as single and separate image using below option or using Camera button

![](http://i.imgur.com/1yDiUG5.png)

Result: Image should be saved as per option selected in compatible format.

##### Export Python Source for Plot: 
Click below button, which generates python source for given plot. Save this source in python file (ex: boxfill_v.py) and execute from command line (python boxfill_v.py). It should generate spreadsheet widget with original plot as it is.

![](http://i.imgur.com/OrHPQkH.png)

##### TODO - Visualization Properties [Pencil]: 
![](http://i.imgur.com/lPt6Dwa.png)

##### TODO - Plot Queue: 
![](http://i.imgur.com/chAY9QB.png)

##### TODO – View Provenance of Current Plot: 
![](http://i.imgur.com/P5asYGO.png)

#### Projects Window: 
![](http://i.imgur.com/LLSLm89.png)

##### Create New Project: 
![](http://i.imgur.com/xblO74p.png)

This button should create new project with empty cells and 1 sheet under it.

##### Open Existing Project: 
![](http://i.imgur.com/iyfKFev.png)

This button should open file chooser dialog where user can import previously saved project (.vt)
It should import all the sheets and recreate all the plots from imported project.

##### Save Project: 
![](http://i.imgur.com/ExZOQ7C.png)

This button should save current selected project into [*.vt] file. It should export all the variables and plot configurations. To verify if project is saved correctly, just import the project into workspace and all the plots and variables should be created as original project.

##### Close Project: 
![](http://i.imgur.com/DjXfrOI.png)

This button closes the existing project in workspace. While closing if there are any unsaved changes present in a project, then dialog box appears asking to save or discard unsaved changes.

#### Calculator Window: 
![](http://i.imgur.com/ljGSHRz.png)

Calculator window allows users to perform mathematical operations on loaded variables. User needs to select variable and use various utilities like sin, cos, tan, sqrt etc on that variable. If operation is successful, then new variable should be created in Variables window. This commands are executed on command line of python, so any invalid operation results in exception. If any exception is caught, then it should be notified to the user on console using logger. New variable created can be used for plotting.

#### Plots Window: 
![](http://i.imgur.com/yNXMrWk.png)

This window contains various plotting algorithms supported by UV-CDAT.

#### 3D Dual Scalar
* **Default**

![](http://i.imgur.com/HIsUeYh.png)

#### 3D Scalar
* **Default** 

![](http://i.imgur.com/nxiQdj4.png)

* **Hovmoller3D**

![](http://i.imgur.com/PIYgrrH.png)

![](http://i.imgur.com/IE3W8yQ.png)

#### 3D Vector
* **Default**

![](http://i.imgur.com/uzYGJvR.png)

#### Boxfill
* **a_boxfill** 

![](http://i.imgur.com/NmzdnCl.png)

* **a_lambert_boxfill**
![](http://i.imgur.com/1sqO9KP.png)

* **a_mollweide_boxfill**

![](http://i.imgur.com/1prguZu.png)

* **a_polar_boxfill**

![](http://i.imgur.com/ijFJfs4.png)

* **a_robinson_boxfill** 

![](http://i.imgur.com/c6StD1U.png)

* **Default**

![](http://i.imgur.com/AXjGY4F.png)

* **Polar**

![](http://i.imgur.com/Rqyvo77.png)

* **Quick**

![](http://imgur.com/0vjskdG)

* **Robinson**

![](http://i.imgur.com/ZE4KF4e.png)

#### Isofill
* **a_isofill**

![](http://i.imgur.com/ysyDztW.png)

* **a_lambert_isofill**

![](http://i.imgur.com/O77wjbB.png)

* **a_mollweide_isofill** 

![](http://i.imgur.com/ugeP3ne.png)

* **a_polar_isofill** 

![](http://i.imgur.com/NrBClHR.png)

* **a_robinson_isofill** 

![](http://i.imgur.com/Aty5dvj.png)

* **Default**

![](http://i.imgur.com/bJUTqpE.png)

* **Polar** 

![](http://i.imgur.com/aTcYXw6.png)

* **Quick** 
![](http://i.imgur.com/q13Q5Fk.png)

* **Robinson**

![](http://i.imgur.com/CYyHI7k.png)

#### Isoline
* **a_isoline** 

![](http://i.imgur.com/B64apwX.png)

* **a_lambert_isoline** 

![](http://i.imgur.com/ZeOK0VI.png)

* **a_mollweide_isoline** 

![](http://i.imgur.com/os2LJV0.png)

* **a_polar_isoline** 

![](http://i.imgur.com/olb5Nb9.png)

* **a_robinson_isoline**

![](http://i.imgur.com/SlPkyra.png)

* **Default** 

![](http://i.imgur.com/xMrTVZD.png)

* **P_and_height** 

![](http://i.imgur.com/UGpycQv.png)

* **Polar**

![](http://i.imgur.com/Qei1PH6.png)

* **Quick**

![](http://i.imgur.com/zWKQ8bL.png)

#### Meshfill
* **a_lambert_meshfill**

![](http://i.imgur.com/HvQtBdF.png)

* **a_meshfill** 

![](http://i.imgur.com/YYF1mK7.png)

* **a_mollweide_meshfill**

![](http://i.imgur.com/PAfrnc3.png)

* **a_polar_meshfill**

![](http://i.imgur.com/Ug4gG84.png)

* **a_robinson_meshfill**

![](http://i.imgur.com/ERYI0c3.png)

* **Default**

![](http://i.imgur.com/kQEfFhB.png)

#### Scatter
* **Default**

![](http://i.imgur.com/4Exre2Q.png)

#### Taylor Diagram
* **Default** 

![](http://i.imgur.com/LhI8tuF.png)

#### Vector
* **Default** 

![](http://i.imgur.com/pGqd7NZ.png)

#### XvsY
* **Default** 

![](http://i.imgur.com/yyf69zl.png)

#### Yxvsx
* **Default** 

![](http://i.imgur.com/OWceYGz.png)

#### Xyvsy
* **Default**

![](http://i.imgur.com/12Nl7BO.png)

#### Colormap Window

Colormap window allow users to change colors of plot. There are various graphical methods available as per user’s needs. User can also edit any non-default graphic method and save it for future usage. 

##### Default Graphical Method [Non-editable]
Default GM is non-editable. Color table is disabled for this method so that user can be prevented from editing Default GM.

![](http://i.imgur.com/zTSzOW2.png)

##### Change Graphical Method
Pick any available graphical method from the dropdown and click on Apply button to use this method for plotting.

![](http://i.imgur.com/ounJIOy.png)

##### Reset Button
Use Reset button to revert any editing of color table. Reset does not work if Apply button is clicked before. It reverts color table to original settings.

##### Blend Function

Select single cell and change color of that cell. Now select other cell in color table and change color of that cell. Click Blend and it should change colors of cells between first and last selected cells as below.
Click Apply for using this method for plotting.

![](http://i.imgur.com/pDoY9ji.png)

##### Rename and Save

User can save this edited graphical method and later import it into UVCDAT for plotting. Rename the GM and apply it. Now click on Save, provide filename and location

![](http://i.imgur.com/WXKen0y.png)

##### Open/Import GM into UVCDAT

Click on Open button, select json file and import it into UVCDAT GUI

![](http://i.imgur.com/i0waUAh.png) 

Color table after import of used defined graphical method. New GM is present in dropdown for users.

![](http://i.imgur.com/0RdT4wQ.png)

#### TODO - Diagnostics 
#### TODO - Climate Tools

















