# ACHILLES - Contact Angle from Molecular Simulations

This is a computer program written in C# to estimate the contact angle automatically from the atomic information from a XYZ file.

The program will give out detailed information of every step mentioned in the paper if debug keyword is turned on.

This includes images with marking of the contact point, tangent, plate surface etc.


# 1. Pre requisite
* Windows 10 Operating System 64 bit
* dot NET 5.0 desktop runtime (link)

# 2. Installation
## Step 1: Download
Download the Achilles from 
[link1](https://myshsu-my.sharepoint.com/:u:/g/personal/sxy021_shsu_edu/EQT_oxRUbBBNlUFvI2tYUFcBu0B9wQt-wMB8aEO1kTUk8A?e=E2TEpD) or 
[link2](https://github.com/ydsumith/Achilles-Contact-Angle)

<img src="https://github.com/ydsumith/Achilles-Contact-Angle/blob/main/Images/image1.PNG" alt="Image 1 not found" width="500"/>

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

<img src="https://github.com/ydsumith/Achilles-Contact-Angle/blob/main/Images/image3.PNG" alt="Image 3 not found" width="200"/>

Here,
* plate --- atom type for plate/platinum
* water --- atom type for water molecules (oxygen or CGMD)
* debug --- 1 for turning on debug for detailed result generation, 0 for minimal output
* rcut --- cutoff radius to perform the neighbor search
* for other items please refer to the journal article.


### 3.3 pathway.txt
This file will contain names of all data files (*.xyz) with coordinate information
<img src="https://github.com/ydsumith/Achilles-Contact-Angle/blob/main/Images/image4.PNG" alt="Image 4 not found" width="500"/>

## 4. Citation
If you find this tool as useful please cite the below paper.

Yesudasan, Sumith. Achilles: A Tool for Contact Angle Estimation from Molecular Dynamics Simulations. Preprints 2021, 2021010148 (doi: 10.20944/preprints202101.0148.v1).

## 5. Bugs and Errors

If you find any issues with this distribution please send me an email with screenshot of your error/issue to sumith . yesudasan @ shsu . edu

### known issues:

Issue # 1:
If you haven't installed the required dot NET distribution then you will get an error like below.

<img src="https://github.com/ydsumith/Achilles-Contact-Angle/blob/main/Images/image7.PNG" alt="Image 7 not found" width="750"/>
