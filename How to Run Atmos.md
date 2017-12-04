[TOC]

# Overview of the models included in Atmos #

## What is the Atmos code? ##
This is a coupled photochemistry-climate code. This model leverages the work by the Kasting, Zahnle, and Catling groups and represents an effort to merge the various versions and features of the codes that have been developed over the years by the groups using the code. Ashley Horan and Shawn Domagal-Goldman, using the past work of Antigona Segura as a guide, coupled the modern versions of photochem and clima together.

The model development was supported by NASA Astrobiology Institute's  Virtual Planetary Laboratory lead team, supported by NASA under cooperative agreement NNH05ZDA001C.

## Atmos pedigree ##

### CLIMA Pedigree ###
This program is a modified version of the climate model SURFTEM made by James Kasting. The program has been modified by Michael Mischna (mm), Alex Pavlov (AP), Kara Krelove (KK), Hilary Justh (HJ), Ravi Kopparapu (RK), Ramses Ramirez(RR), and Antigona Segura (AS). Some changes are identified with the initials of the author.


## Top level code structure ##
The top level structure of the code looks like:
```
.
|-- CLIMA/
|-- COUPLE/
|-- Clima.run*
|-- ClimaMain.f*
|-- ClimaMake
|-- IDL/
|-- INCLUDE/
|-- IO/
|-- LICENSE.txt
|-- OBJECT_COUPLE/
|-- PHOTOCHEM/
|-- PhotoMain.f
|-- PhotoMake
|-- README.md
|-- README_GitBranchManagement
|-- RunModels.sh*
|-- SAVEOUT/
|-- TestModels.sh*
|-- atmos_tree.txt
|-- atmos_tree2.txt
|-- clima_1step.run
|-- couple.f
|-- fort.5552
|-- fort.6969
|-- fort.89
|-- fort.93
|-- fort.96
|-- help_me.txt
|-- read.me
|-- templates/
`-- todo.txt
```
The `CLIMA` folder contains the 1-dimensional (1D) climate model while the `PHOTOCHEM` folder contains the 1D photochemistry model. The make files for both models, however, are at the top level of the Atmos code.




# CLIMA, the 1D climate model #
## CLIMA code structure ##
The top level structure of the climate model, CLIMA, looks like:
```
CLIMA
|-- CONVEC/
|-- COPIES/
|-- COUPLE/
|-- DATA/
|-- IHZ_STARS/
|-- INCLUDE/
|-- IO/
|-- OBJECT_CLIMA/
|-- OBJECT_RRTM/
|-- OHZ_STARS/
|-- OLD_VERSIONS/
|-- PLUME/
|-- PRTCL/
|-- PS_FILES/
|-- RADTRANS/
|-- RRTM/
|-- SETUP/
|-- STAR_Mass_Teff_logG/
|-- STEAM/
|-- copy.py
`-- license.txt
```
The `IO` folder is where the simulation specific data and inputs are placed. The code is mostly written in f77 but is compiled in f90 and it contains some f90 features. ***Units in cgs unless otherwise is stated.***

This code is a 1-D, cloud-free, radiative-convective climate model. The calculation of temperature profiles begins with an initial temperature-pressure profile and a solar constant. The net absorbed solar radiation is calculated by a delta two-stream approximation (Toon, et al. JGR Vol. 94, 16287-16301, 1989). It uses 4-term correlated k coefficients to parameterize absorption by O3, CO2, H2O, O2 and CH4 in 38 spectral intervals.

The IR is calculated by the RRTM routine developed by Mlawer et. al (JGR, Vol.102 (D14), 16663-16682, 1997). It uses 16 term sums in each of its spectral bands in which the k-coefficients are concentrated in areas of most rapidly changing absorption. The version 3.0 of RRTM was implemeted on August/2003 (www.rtweb.aer.com).

When the mixing ratio of CO2 is greater than CO2MAX, the maximum level of CO2 that RRTM can manage, the former IR subroutine is used. (Pavlov et al. J. Geophys. Res. 105: 11,981-11,990, 2000).

Temperature in each layer is calculated from:
```
              dT/dt = - (g/c_p) dF/dp
```
where the derivates are partial and T= temperature, t= time, g= gravitational constant, F=Flux, c_p= Heat capacity, and p=pressure.

Two types of reach convergence have been set up. One uses a non-strict time stepping mode which is faster and better for high O2-low CO2 runs, like present Earth. The other one is slower but needed on high CO2 atmospheres. 

This model can work alone or coupled to a photochemical model. Modifications for the coupled mode were made by Kara Krelove.  

Input data files required by the program are:
```
     Unit   File
      3     H2O_tables.pdat      
      4     solar_data_38.pdat (Read by 2-stream code)
      8     nearir_expsums.pdat
      9     CO2_tables.pdat
     20     ir_expsums.pdat
     21     BIG_DATAFILE.dat
```

The vertical grid is staggered between temperature and flux grid points. The flux grid is defined from the very top of the atmosphere (J=1) to the ground (J=ND). The temperature grid points are halfway between the flux points, except for T(ND) which is located at the ground.

PARAMETERS:
```
   ND = # OF ALTITUDE POINTS  (J)
   NF = # OF FREQUENCIES  (N)
   NA = # OF ANGLES  (M)
   NS = # OF CHEMICAL SPECIES  (I)
   NT = # OF TEMPERATURES IN THE STEAM TABLE
   NSOL = # OF SOLAR FREQUENCIES
   T = TEMPERATURE (K)
   P = PRESSURE (bar)
   Z = LOG PRESSURE + A CONSTANT (ZCON)
   PF = PRESSURE AT FLUX GRID POINTS
   ZF = LOG P AT FLUX POINTS
   ALT = ALTITUDE (KM)
   GAM = DTDZ
   BVK = PLANCK FUNCTION
   LAM = WAVELENGTHS (MICRONS)
   AV = FREQUENCIES (1/S)
   TAU = SLANT OPTICAL DEPTH TO OTHER PRESSURE LEVELS
   F = INTEGRATED NET FLUX
   FS = INTEGRATED SOLAR FLUX
   FI = SPECIES MIXING RATIOS   1 = water, 2 = co2, 3 = ch4, 4 = o3, 5 = ethane
   FH2O - H2O MIXING RATIO
   T,TN - TEMPERATURES
   FLAGCONVEC - Tags for the type of convection
                1. = Water moist adiabat
                2. = Water dry diabat
                3. = CO2 adiabat 
                0. = Non convective layer
```



## How to run CLIMA: Basics ##

Before you start compiling and running the code, make sure your input files make sense to the problem you are addressing. The input files that are needed for the climate code part of the 'Atmos' are: 

1. input_clima.dat, where several parameters like the number of steps to run the model, the surface and the top pressure, surface temperature and surface albedo, solar constant and other switches are varied.  
2. mixing_ratios.dat, where the species mixing ratios are adjusted. 

*Note*: You only need to change these files once before the start of the run. There are standard set of input files already included with the release. They are located in atmos/CLIMA/IO/TEMPLATES/ location. The three templates that are available currently: 

1. Archean Earth + Haze 
2. Archean Earth + Haze + Sulfur species 
3. Modern Earth template that reproduces modern Earth. 

We will soon add 'Early and Current Mars' templates too.

For just testing the code, You can copy one of these template files (i.e, both input_clima.dat and mixing_ratios.dat, for each of the three types of the templates) to your input directory `atmos/CLIMA/IO`. Then, after compiling and running and getting a feel for the code, you can change the `input_clima.dat` and `mixing_ratios.dat` according to your needs.
 
Once the input file parameters are properly chosen, it is time to compile the code. There is a makefile in the top level directory (atmos) called `ClimaMake`.
It is always better to start with `cleaning` the code with `ClimaMake clean`: 

```
make -f ClimaMake clean
```

 To compile the Climate code portion, simply use the command:
```
make –f ClimaMake
```

After compiliation, time to run the code:
```
./Clima.run
```

To understand the output, refer to: [What Does The Converged Output Looks Like?](https://bitbucket.org/themartians/atmos/wiki/Converged_Output_Examples)

If for any reason the code is not compiling or running properly for your planetary case, you can check the main Climate code to address the issue. The main Climate code is called ```ClimaMain.f```, and is located in the main atmos folder. 


## How to run CLIMA: Variations ##

### Forward Runs ###
Running the Climate code for several steps (sometimes 100s or 1000s) is called "Forward run". This is where we run the code for convergence, determining the surface temperature self-consistently from the fluxes. 

### Inverse Runs ###
There is another way to run the code, called "inverse" calculations. This inverse calculation skips the temperature calculation within the code, and the user specifies the surface temperature, rather than let the code calculate self-consistently, and obtains the corresponding fluxes. The code is not run for any 'convergence' here, and this method is very quick. All the habitable zone calculations that have been published with this model have used this inverse calculation method. There are advantages and disadvantages, and how much error we are ok to tolerate with inverse calculations. 


# PHOTOCHEM, the 1D photochemical model #

## PHOTOCHEM code structure #
The top level structure of the photochemical model, PHOTOCHEM, looks like:
```
PHOTOCHEM
|-- DATA/
|-- DOCUMENTS/
|-- INPUTFILES/
|-- LINPACK/
|-- OBJECTFILES/
|-- OUTPUT/
|-- QUADPACK/
|-- SUBROUTINES/
|-- TODOlist
`-- convdist.f
```

## How to run the 'Photochem' portion of the 'Atmos'##

Similar to running the Climate code, Photochem also needs to be compiled before doing runs but this has been conveniently accounted for in a mini script called 'RunModels.sh'. Photochem model allows the user to run a variety templates that incorporate input files for various atmospheric cases that are then used in order to run Photochem. Users can choose to run one of the following atmospheric cases:

* Archean+haze (models Archean Earth)
* High O2 (templates to perform studies on false positives)
* Mars (Models present day Mars)
* ModernEarth (Models present day Earth)
* ModernEarthS+CL (Models present day Earth with added sulfur and chlorine chemistry)
* Titan (Uses up to date data from the Cassini Huygens mission) 
* Wasp12b (for Hot Jupiter case studies)

So, in order to use the RunModels.sh script, in the command line, use the command: 
```
	./RunModels.sh
```

When running RunModels.sh for the first time it may need to be compiled as well (separately from compiling photochem) Use this command if necessary, to compile RunModels.sh:
```
	Chmod u+x RunModels.sh
```

Once RunModels.sh is compiled once, you should not need to compile it again. If the following RunModels.sh questions do not appear in the command window upon running the script, then it needs to be compiled.

First, you will be asked to type in the name of the template you wish to use. You may choose from the list of templates above. Next, you will be asked if you want to compile Photochem, (if you do, it will do a clean make) answer with y or n. The final Photochem question will be "Do you want to run Photochem?", again, answer with y or n. 
Upon answering yes, Photochem will then run until it has reached a converged solution using the template that you specified. Different templates may take different amounts of time to converge but the default maximum for Photochem is 10,000 steps. This means that if the model does not come to a converged solution in 10,000 steps, the model will quit. To understand the output, refer to: [What Does The Converged Output Looks Like?](https://bitbucket.org/themartians/atmos/wiki/Converged_Output_Examples) 

To summarize, use the following steps to Run Photochem with RunModels.sh:

1. Choose the template you wish to run
2. Run RunModels.sh 
3. Answer y or n to the question with regard to compiling photochem
4. Answer y or n to the question with regard to running photochem
5. Examine output files in the PHOTOCHEM directory

Now, the way ```RunModels.sh``` works is this: it essentially copies the input files that are in the directory of the specified template, and copies them into the input files directory within PHOTOCHEM. This copy method is convenient when switching from one template case to another, but it is not so efficient when running the same template again and again. To maximize efficiency, you as the user, can follow these steps for iterative runs of the same template. To clarify, it is best to use ```RunModels.sh``` to copy the necessary input files for the first time, but thereafter, this method may be more suitable, and is very similar to the Climate method. To compile Photochem without ```RunModels.sh```, one can use the command:

```
make –f Photomake 
```
or
```
make –f Photomake clean
```
These commands are for regular compiles and clean compiles respectively. To run Photochem use the command:
```
./Photo.run
```

This is the executable for the main Photochem source code which is entitled ```PhotoMain.f```.  This can also be found in the main atmos directory along with ```ClimaMain.f````. 

## Creating a new template for PHOTOCHEM ##

### What's in the PHOTOCHEM TEMPLATES folder? ##
The ```TEMPLATES``` folder contains the following files:
````
.
|-- PLANET.dat
|-- in.dist
|-- input_photchem.dat
|-- parameters.inc
|-- reactions.rx
`-- species.dat
```
Each one of these files need to be modified for the particular application.


# Coupled photochemistry-climate model#

## Coupled model code structure #

## How to run the coupled Clima-Photochem model #

Manual Coupling Instructions for Atmos:

The power of the coupled model is interactive chemistry. The climate responds to the photochemistry, and the photochemistry, in turn, responds to the atmosphere's temperature. The user initially needs to run ONE of the models uncoupled (ICOUPLE=0) to generate an initial atmospheric state. There may be some internal hardcoding, actually, that assumes PHOTO is being run first. But, if the user wants to run the Clima stand-alone, then set ICOUPLE = 0 in Clima code, and that should run Clima only. Here are the steps for "manual" coupling:

1. Run Photo uncoupled (set ICOUPLE = 0 in input_photochem). Photo will automatically generate coupling files in the /COUPLE folder for clima to use (or not). These files are:
  * fromPhoto2Clima.dat: contains altitude, pressure, O3, water, Ch4, CO2, c2h6
  * hcaer.photoout.out: hydrocarbons in the atmosphere
  * mixing_ratios.dat: mixing ratio file for clima
  * time_frak_photo.out: time ago (billions of years), pressure at bottom of atmosphere, fractal particles 
    (=1 if yes), type of star (see PHOTOCHEM/INPUTFILES/README.txt), monsize (see PHOTOCHEM/INPUTFILES/README.txt), number of atmospheric layers.

2. Turn on ICOUPLE (=1) in clima.  Turning on coupling means Clima will ignore certain inputs in 
input_clima.dat because it now gets these from the photochemical model outputs, and it will ignore the mixing_ratios.dat in CLIMA/IO, instead reading this in from /COUPLE/mixing_ratios.dat. You do not need to change PG0 (surface pressure) in input_clima when coupling is on. Clima gets this from time_frak_photo.out.  You also do not need to change SOLCON in input_clima. It will scaled this based on TIMEGA in time_frak_photo.
 
3. Run Clima. When it finishes, it will generate certain files for Photo:
  * fromClima2Photo.dat: file with altitude, temperature, water mixing ratio
  * hcaer.climaout.out: sanity check that clima is dealing with hydrocarbons properly. You can ignore this. 

4. Set ICOUPLE = 1 in input_photochem and run photo...
5. Run clima...
6. Run photo...   
When do you stop? Up to whatever convergence criteria you are happy with.

Automatic Coupling Instructions for Atmos:


# References #
Mlawer et. al (JGR, Vol.102 (D14), 16663-16682, 1997)
Pavlov et al. J. Geophys. Res. 105: 11,981-11,990, 2000