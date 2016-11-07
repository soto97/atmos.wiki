[Go back to 'README' for Atmos](https://bitbucket.org/vpl/atmos)

***If you want to run the 'Climate' portion of 'Atmos', do this:***

Before you start compiling and running the code, make sure your input files make sense to the problem you are addressing. The input files that are needed for the climate code part of the 'Atmos' are: (1) input_clima.dat, where several parameters like the number of steps to run the model, the surface and the top pressure, surface temperature and surface albedo, solar constant and other switches are varied.  (2) mixing_ratios.dat, where the species mixingratios are adjusted. Note that, You only need to change these files once before the start of the run. There are standard set of input files already included with the release. They are located in atmos/CLIMA/IO/TEMPLATES/ location. The the three templates that are available currently (1) Archean Earth + Haze (2) Archean Earth + Haze + Sulfur species (3) Modern Earth template that reproduces modern Earth. We will soon add 'Early and Current Mars' templates too.

For just testing the code, You can copy one of these template files (i.e, both input_clima.dat and mixing_ratios.dat, for each of the three types of the templates) to your input directory 'atmos/CLIMA/IO'. Then, after compiling and running and getting a feel for the code, you can change the 'input_clima.dat' and 'mixing_ratios.dat' according to your needs.
 
Once the input file parameters are properly chosen, it is time to compile the code. There is a makefile in the top level directory (atmos) called 'ClimaMake'.
It is always better to start with 'cleaning' the code with 'ClimaMake clean': 
-       make -f ClimaMake clean

 To compile the Climate code portion, simply use the command:
-	make –f ClimaMake

After compiliation, time to run the code:
-       ./Clima.run

To understand the output, refer to: [What Does The Converged Output Looks Like?](https://bitbucket.org/ravikopparapu/output-examples/wiki/Converged%20Output%20Examples)

If for any reason the code is not compiling or running properly for your planetary case, you can check the main Climate code to address the issue. The main Climate code is called ClimaDecoupled.f, and is located in the main atmos folder. 



***If you want to run the 'Photochem' portion of the 'Atmos', do this:***

***If you want to run the coupled Clima-Photochem model, do this:***

