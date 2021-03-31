# ACHILLES - Contact Angle from Molecular Simulations

This is a computer program written in C# to estimate the contact angle automatically from the atomic information from a XYZ file.

The program will give out detailed information of every step mentioned in the paper if debug keyword is turned on.

This includes images with marking of the contact point, tangent, plate surface etc.

Do you want Achilles to include a feature or have a bug? ([report here](https://github.com/ydsumith/Achilles-Contact-Angle/issues))


# 1. Pre requisite
* Windows 10 Operating System 64 bit
* dot NET 5.0 desktop runtime ([.NET Desktop Runtime 5.0.4](https://dotnet.microsoft.com/download/dotnet/thank-you/runtime-aspnetcore-5.0.4-windows-x64-binaries))

Don't get confused with 1) SDK, 2) ASP.NET Core Runtime and 3) .NET Runtime.

What you need is "**.NET Desktop Runtime 5.0.4**"

# 2. Installation
## Step 1: Download
Download the Achilles v2 from 
[link1](https://myshsu-my.sharepoint.com/:u:/g/personal/sxy021_shsu_edu/EQT_oxRUbBBNlUFvI2tYUFcBu0B9wQt-wMB8aEO1kTUk8A?e=E2TEpD) or 
[link2](https://github.com/ydsumith/Achilles-Contact-Angle)

<img src="https://github.com/ydsumith/Achilles-Contact-Angle/blob/main/Images/image1.PNG" alt="Image 1 not found" width="800"/>

## Step 2: Unzip the files

Use 7zip or alternate software to unzip the ACHILLES to a local folder.
After unzipping it will appear as **net5.0**

<img src="https://github.com/ydsumith/Achilles-Contact-Angle/blob/main/Images/image%202.PNG" alt="Image 2 not found" width="500"/>

If you open that folder you will find information as below.

<img src="https://github.com/ydsumith/Achilles-Contact-Angle/blob/main/Images/image5.PNG" alt="Image 5 not found" width="500"/>


## 3. Usage

All calculations, input files and output files follow [LAMMPS real units](https://lammps.sandia.gov/doc/units.html) unless specified.

### 3.1 data file xyz

The expected input for this software is xyz format as given below.

<img src="https://github.com/ydsumith/Achilles-Contact-Angle/blob/main/Images/image6.PNG" alt="Image 6 not found" width="600"/>

### 3.2 config.txt

This file will contain all necessary parameters to control the calculation.

<img src="https://github.com/ydsumith/Achilles-Contact-Angle/blob/main/Images/image3.PNG" alt="Image 3 not found" width="400"/>

Here,  
plate   --- atom types for solid substrate (if you have more than one type of atom, then separate them with a white space)  
water   --- atom types for liquid droplet (if you have more than one type of atom, then separate them with a white space)  
debug   --- 1 for turning on debug for detailed result generation, 0 for minimal output  
rcut    --- cutoff radius to perform the neighbor search  
for other items please refer to the journal article.  


### 3.3 pathway.txt  
This file will contain names of all data files (*.xyz) with coordinate information  
<img src="https://github.com/ydsumith/Achilles-Contact-Angle/blob/main/Images/image4.PNG" alt="Image 4 not found" width="500"/>

### 3.4  Execute via CMD
The best way to run ACHILLES is through CMD window.  
If everything goes well, then you will see a message as shown below.  

<img src="https://github.com/ydsumith/Achilles-Contact-Angle/blob/main/Images/image8.PNG" alt="Image 8 not found" width="400"/>

Additionally, you can see all the details of the calculations performed and results from the logfile (sample below)

<img src="https://github.com/ydsumith/Achilles-Contact-Angle/blob/main/Images/image9.PNG" alt="Image 9 not found" width="750"/>

Further, the user can also visualize each step of the processing through high quality image outputs (sample below)

<img src="https://github.com/ydsumith/Achilles-Contact-Angle/blob/main/Images/image10.PNG" alt="Image 10 not found" width="750"/>


## 4. Citation
If you find this tool as useful please cite the below paper.

Yesudasan, Sumith. Achilles: A Tool for Contact Angle Estimation from Molecular Dynamics Simulations. Preprints 2021, 2021010148 (doi: 10.20944/preprints202101.0148.v1).

## 5. Bugs and Errors

If you find any issues with this distribution please send me an email with screenshot of your error/issue to sumith . yesudasan @ shsu . edu

### known issues:

Issue # 1:
If you haven't installed the required dot NET distribution then you will get an error like below.

<img src="https://github.com/ydsumith/Achilles-Contact-Angle/blob/main/Images/image7.PNG" alt="Image 7 not found" width="750"/>
