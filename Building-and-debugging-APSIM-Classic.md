# Building APSIM Classic

## Introduction
The APSIM Classic software is the predecessor to the APSIM NextGen crop modelling tool. It is written in a combination of C++, Fortran and C# code. The following URL contains documentation that describes it in more detail:
https://www.apsim.info/documentation/model-documentation/

## Building APSIM from source
Building APSIM Classic from source is explained in the following section.
 
[Building APSIM from source](https://www.apsim.info/documentation/model-documentation/developer-documentation/building-apsim-from-source/)
 
There are several steps outlined in the above page. However, this guide aims to include any additional required steps and omits any redundant steps.

Step by step 
* Clone the APSIM Classic codebase: git clone https://github.com/APSIMInitiative/APSIMClassic
* Download the build libraries: https://apsimdev.apsim.info/APSIMClassicFiles/BuildLibraries.7z
* Extract the build libraries at the same directory level as the classic source code:

![image](https://github.com/joesaddigh/ApsimX/assets/39386448/20bcb413-4a3a-40b6-a333-fbdf3b33b9cf)
 
 
* Install the latest NUnit 2.x version from the following site: [NUnit](https://nunit.org/)
* Configure the build for debug mode by editing the following file: `APSIMClassic\Model\Build\Win32VSCPP.make`:
 
![image](https://github.com/joesaddigh/ApsimX/assets/39386448/ae5165e5-9bae-44de-a4a0-64c20bcfd1b3)
 
 
* Configure the compiler version to use. The example below is set to use VS 2022:
File: `APSIMClassic\Model\Build\BuildAll.bat`

Command: 
`call "C:\Program Files\Microsoft Visual Studio\2022\Professional\Common7\Tools\VsDevCmd.bat"`
 

![image](https://github.com/joesaddigh/ApsimX/assets/39386448/ca69f562-3ebb-4ff5-95ea-8971ee3b75f8)
 
 
* Comment out Cotton from the build script: `APSIMClassic\Model\Build\BuildAll.xml` or obtain the password from somebody who is working on Classic and place this on the root of your C drive.

![image](https://github.com/joesaddigh/ApsimX/assets/39386448/5dd381ba-63b3-4e45-a12a-d0bf1520c36e)

 

* Run the build script: `APSIMClassic\Model\Build\BuildAll.bat`
* Build output goes here: `APSIMClassic\Model\Build\BuildAllOutput.xml`


## Debugging Classic
* Open APSIM Classic and load a simulation that you want to debug.
* Export a specific experiment by right clicking and selecting “Export to .sim…”

![image](https://github.com/joesaddigh/ApsimX/assets/39386448/d3b410de-ca09-4e37-b089-485e561557c4)

 
* Open the Classic Sorghum Solution file in Visual Studio 2022: `APSIMClassic\Model\Sorghum\Sorghum.sln`
* Right click on the project and select properties. Under the Debugging section, update the Command to use `APSIMClassic\Model\ApsimModel.exe` and the Command Arguments to the location of the .sim file that was previously exported. 
 
 
![image](https://github.com/joesaddigh/ApsimX/assets/39386448/41dd3550-34a4-473a-b991-382db19dc7d6)

 
* Run APSIM in the debugger. This will run the simulation that is specified in the Command Arguments above. 

![image](https://github.com/joesaddigh/ApsimX/assets/39386448/c7bcdbdf-6805-438a-9d41-c84798aa477d)
 

Once this has finished, you can view the output in the UI by running the following: "APSIMClassic\Model\ApsimUI.exe" to observe the simulation run output.
 
 
**Warnings**
If you run the simulation through the APSIM UI it will delete the .sim file that was previously exported/generated and therefore you will need to regenerate it.
 

