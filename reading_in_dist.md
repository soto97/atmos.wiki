# Reading in.dist #
Reading the `in.dist` file is non-intuitive, because it lumps together a large number of initialization tables that have varying sizes. Here we describe this file and how its read by the PHOTOCHEM software.

We are going to describe the `in.dist` file backwards, start at the bottom of the file where we find the last table in the file, which is for particles.