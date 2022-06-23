# FreeSurfer

[FreeSurfer (FS)](https://surfer.nmr.mgh.harvard.edu/) is an open-source neuroimaging toolkit for processing, analyzing, and visualizing human brain MR images. FS's main command *recon-all* can take several hours to process, so the ability to batch process many files in parallel using clusters, such as ARC is very important to analyze neuroimaging data in a timely manner.

In this tutorial, we will teach you three processing recipes:

1. Batch processing files using the *recon-all* command;

2. Generate a spreadsheet with volumetric measurements from the files you processed using *recon-all*;

3. Convert FS's segmentation masks back to native space and Nift file format.

 