- [Overview of the models included in Atmos](#overview-of-the-models-included-in-atmos)
  * [What is the Atmos code?](#what-is-the-atmos-code-)
  * [Atmos pedigree](#atmos-pedigree)
  * [CLIMA Pedigree](#clima-pedigree)
  * [Top level code structure](#top-level-code-structure)
- [CLIMA, the 1D climate model](#clima-the-1d-climate-model)
  * [CLIMA code structure](#clima-code-structure)
  * [How to run CLIMA: Basics](#how-to-run-clima-basics)
  * [How to run CLIMA: Variations](#how-to-run-clima-variations)
    + [Forward Runs](#forward-runs)
    + [Inverse Runs](#inverse-runs)
- [PHOTOCHEM, the 1D photochemical model](#photochem-the-1d-photochemical-model)
  * [PHOTOCHEM code structure](#photochem-code-structure)
  * [How to run the 'Photochem' portion of the 'Atmos'](#how-to-run-the-photochem-portion-of-the-atmos)
  * [Creating a new template for PHOTOCHEM](#creating-a-new-template-for-photochem)
    + [What's in the PHOTOCHEM TEMPLATES folder?](#whats-in-the-photochem-templates-folder)
    + [parameters.inc](#parametersinc)
    + [PLANET.dat](#planetdat)
    + [input_photochem.dat](#input-photochem-dat)
    + [in.dist](#indist)
    + [species.dat](#speciesdat)
    + [reactions.tx](#reactionstx)
- [Coupled photochemistry-climate model](#coupled-photochemistry-climate-model)
  * [Coupled model code structure](#coupled-model-code-structure)
  * [How to run the coupled Clima-Photochem model](#how-to-run-the-coupled-clima-photochem-model)
- [References](#references)

# Overview of the models included in Atmos 

## What is the Atmos code? 
This is a coupled photochemistry-climate code. This model leverages the work by the Kasting, Zahnle, and Catling groups and represents an effort to merge the various versions and features of the codes that have been developed over the years by the groups using the code. Ashley Horan and Shawn Domagal-Goldman, using the past work of Antigona Segura as a guide, coupled the modern versions of photochem and clima together.

The model development was supported by NASA Astrobiology Institute's  Virtual Planetary Laboratory lead team, supported by NASA under cooperative agreement NNH05ZDA001C.

## Atmos pedigree 

## CLIMA Pedigree 
This program is a modified version of the climate model SURFTEM made by James Kasting. The program has been modified by Michael Mischna (mm), Alex Pavlov (AP), Kara Krelove (KK), Hilary Justh (HJ), Ravi Kopparapu (RK), Ramses Ramirez(RR), and Antigona Segura (AS). Some changes are identified with the initials of the author.

## Top level code structure 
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

# CLIMA, the 1D climate model 


## CLIMA code structure 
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

## How to run CLIMA: Basics 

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
To understand the output, refer to: [What Does The Converged Output Looks Like?](https://bitbucket.org/soto97/atmos/wiki/Converged_Output_Examples)

If for any reason the code is not compiling or running properly for your planetary case, you can check the main Climate code to address the issue. The main Climate code is called ```ClimaMain.f```, and is located in the main atmos folder. 

## How to run CLIMA: Variations 

### Forward Runs 
Running the Climate code for several steps (sometimes 100s or 1000s) is called "Forward run". This is where we run the code for convergence, determining the surface temperature self-consistently from the fluxes. 

### Inverse Runs 
There is another way to run the code, called "inverse" calculations. This inverse calculation skips the temperature calculation within the code, and the user specifies the surface temperature, rather than let the code calculate self-consistently, and obtains the corresponding fluxes. The code is not run for any 'convergence' here, and this method is very quick. All the habitable zone calculations that have been published with this model have used this inverse calculation method. There are advantages and disadvantages, and how much error we are ok to tolerate with inverse calculations. 

# PHOTOCHEM, the 1D photochemical model 

## PHOTOCHEM code structure 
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

## How to run the 'Photochem' portion of the 'Atmos'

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
Upon answering yes, Photochem will then run until it has reached a converged solution using the template that you specified. Different templates may take different amounts of time to converge but the default maximum for Photochem is 10,000 steps. This means that if the model does not come to a converged solution in 10,000 steps, the model will quit. To understand the output, refer to: [What Does The Converged Output Looks Like?](https://bitbucket.org/soto97/atmos/wiki/Converged_Output_Examples) 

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

This is the executable for the main PHOTOCHEM source code which is entitled ```PhotoMain.f```.  This can also be found in the main atmos directory along with ```ClimaMain.f```. 

## Creating a new template for PHOTOCHEM 

### What's in the PHOTOCHEM TEMPLATES folder? 
The ```TEMPLATES``` folder contains the following files:

```
.
|-- PLANET.dat
|-- in.dist
|-- input_photchem.dat
|-- parameters.inc
|-- reactions.rx
`-- species.dat
```

Each one of these files need to be modified for the particular application.

### parameters.inc 
The `parameters.inc` files contains a number of parameter declarations for the photochemical code. Each line in the file has the format `PARAMETER(variable=value, variable=value,etc.)`, and the variables included in each line are:

line 1: 4 integers.  NZ,NQ,NP,NQ1
:  NZ is the number of atmospheric layers in the model. NQ is the number of long-lived species in the model. NQ1 is the number of long-lived species + the number of particles species computed separately (most runs have particles as long-lived so NQ=NQ1). NP the number of particle species

line 2: 2 integers. NEQ,LDA
:

line 3: 5 integers. NR, NSP, NSP1, NSP2, NMAX
:       NR the number of photochemical reactions in the model run. NSP2 is the total number of species in the model (including long lived, short-lived and inert)

line 4: 2 integers. kw,kj
:       KW is the maximum number of wl intervals. KJ is the number of photolysis reactions

line 5: 1 integer. ks
:       KS is the # of photochemical species

line 6: 1 integer. NAQ
:        NAQ is the number of aqueous phase species

line 7: 1 integer. NT
:        NT is the number of temperatures in sulfate/H2O vapor pressure file (DATA/aerosol.table)

line 8: 1 integer. NF
:        NF=number of pressures per temperature in DATA/aerosol.table

line 9: 3 integers. ML,ML1,ML2
:

line 10: 1 integer. kin
:        KIN is the file unit for cross sections (opened and closed each usage)

### PLANET.dat 
The `PLANET.dat` file includes information about the planet being simulated, e.g., Earth or Mars, etc. The contents of this file look like (this example is for Mars):

```
373.0    = G, Gravity - Earth=980.7, Mars=373.0
0.43     = FSCALE, Solar Flux Scaling - Earth=1.0, Mars=0.43
0.215    = ALB, Surface Albedo - Earth=0.25, Mars=0.215
1.5E6    = ZTROP, Height of the tropopause - typically Earth=11km, Mars=15km
0.01     = FAR       Ar partial pressure on modern Earth  = ? for Mars
3.3766E8 = R0    Radius of Earth  - this times 0.53 for Mars (verify)
0.0063   = P0  = surface pressure of modern Earth in atm ( 0.0063 for Mars)
MARS     = PLANET  string naming the planet for extra changes (MARS is the only other option for the moment)
3.5      = TIMEGA - time in Ga, for modifying the solar flux
0        = IRESET
13       = msun

-below here are not read in.  They are from Shawn's Planet.earth file but are handled differently here.

choices for msun (these numbers are from photgrid.f)
      msun = 12    !Gj 581 from Lucianne
      msun = 13    !high resolution solar data from ATLAS1/3 (Thullier et al 2004)
      msun = 14    !kevin's data from photo.dat
      msun = 15    !AD Leo from VPL climate DB
      msun = 16    !AD LEO from VPL website
      msun = 17    !T3200.dat
      msun = 18    !K2V
      msun = 19    !F2V
      msun = 76    !GJ876
      msun = 20    !M8V
      msun = 21    !M5V
      msun = 22    !G0V star for wasp12b (first Hot Jupiter model)

11    = JTROP, Grid layer marking the tropopause height, depends on ZTROP and DELZ
1.0E5 = DELZ, Height of each atm layer - Earth=1.0E5, Mars=2.0E5 (cm)
```

### input_photochem.dat
The settings for the actual photochemical calculations are set in ```input_photchem.dat```, which looks like: 
```
*** Set parameters for the Mars Sholes ***
* Write the number after the 11th space
*2345678901Here

AGL=       0.5
ISEASON=   1
IZYO2=     0
LGRID=     0
IO2=       0
INO=       1
EPSJ=      1.E-9
PRONO=     0.0
frak=      0
HCDENS=    0.63
ICOUPLE=   0
monsize=   0
ZY=	   50.

C ***** SET MODEL PARAMETERS *****
C     AGL = DIURNAL AVERAGING FACTOR FOR PHOTORATES
C     ISEASON = TELLS WHETHER P AND T VARY WITH TIME (THEY DON'T FOR
C               ISEASON < 3)
C     IZYO2 = TELLS WHETHER SOLAR ZENITH ANGLE VARIES WITH TIME (0 SAYS
C             IT DOESN'T; 1 SAYS IT DOES)
C     LGRID = 0  USE OLD JPL WAVELENGTH GRID
C     LGRID = 1  USE HIGH RESOLUTION GRID (SEE ALSO GRID.F)
C                IF LGRID=1, IO2 and INO should be set to 2
C     IO2 = 0 FOR ALLEN AND FREDERICK O2 SCHUMANN-RUNGE COEFFICIENTS
C         = 1 FOR EXPONENTIAL SUM FITS (FOR LOW-O2 ATMOSPHERES)
C         = 2 FOR USING HIGH RESOLUTION CROSS SECTION
C     INO = 0 FOR ALLEN AND FREDERICK NO PREDISSOCIATION COEFFICIENTS
C         = 1 FOR MODIFIED CIESLIK AND NICOLET FORMULATION
C         = 2 USE OUT.NOPRATES FILE
C     EPSJ = AMOUNT BY WHICH TO PERTURB THINGS FOR JACOBIAN CALCULATION
C     PRONO  = COLUMN-INTEGRATED NO PRODUCTION RATE FROM LIGHTNING IN
C              EARTH'S PRESENT ATMOSPHERE
C     FRAK = 0  use Mie scattering for hydrocarbon particles
C          = 1  use Fractal scattering for hydrocarbon particles
C     HCDENS = 0.63 g/cm^3 (Archean hydrocarbon density - Trainer et al 2006)
C            = 0.8 g/cm^3 (titan tholins - Trainer et al 2006)
C 	     = 1.0 g/cm^3 (old suspicious default value)
C     ICOUPLE = 0 to turn off coupling / 1 to turn on coupling
C             = 0 to use old formatting (E7.2 for VDEP and FIXEDMR)
C     MONSIZE = 0 for 0.05 um monomers for fractal particles
C      	      = 1 for 0.01 um monomers for fractal particles
C	      = 2 for 0.02 um monomers for fractal particles
C	      = 3 for 0.07 um monomers for fractal particles
C	      = 4 for 0.10 um monomers for fractal particles
C     ZY      = solar zenith angle
```

### in.dist 
The ```in.dist``` file contains the initial conditions for your photochemical run. This file has data in a fixed format. `in.dist` mixes a number of tables of information, including mixing ratio profiles, temperature/density profiles, and particle profiles. This file also includes the verticle temperature profile. Since all of this data is combined into one file, this table is [tricky to read](https://bitbucket.org/soto97/atmos/wiki/reading_in_dist).

You must provide a prescribed temperature profile for the photochemistry simulations. PHOTOCHEM does **not** solve for temperature, but instead uses the prescribed temperature profile. To get a solution for the vertical temperature, you need to run PHOTOCHEM coupled with CLIMA and you will likely need to iterate until the coupled modeling converges on a solution.  

If you perturb your input files too much compared to in.dist, convergence may never happen.  You may need to slowly step from one part of parameter space to another, which is annoying, but sometimes necessary.  To do this, get an in.dist that works for a starting part of parameter space. How do you know you're converging? The photochemical model should converge in less than 10000 steps (hopefully a lot less!). Perturb a quantity in the input files a little bit, then run the model to convergence. Next, copy the out.dist into in.dist. Once again, perturb the quantity some more, followed by run the model, which produces a new out.dist. Repeat this process again and again until you reach your target region of parameter space. Yep, this is tedious but it's part of doing science.
  

### species.dat 
`species.dat` is the input file to control the lower and the upper boundary conditions of long lived and short lived species. This file also helps determine the mixing ratio of long lived species.

### reactions.tx 
`reactions.rx` is the file that stipulates all of the reactions in the model. There are a number of reactions.rx files for different scenarios.



# Coupled photochemistry-climate model

## Coupled model code structure 

## How to run the coupled Clima-Photochem model 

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


# References 
Mlawer et. al (JGR, Vol.102 (D14), 16663-16682, 1997)
Pavlov et al. J. Geophys. Res. 105: 11,981-11,990, 2000
