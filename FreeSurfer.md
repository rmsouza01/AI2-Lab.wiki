# FreeSurfer

[FreeSurfer (FS)](https://surfer.nmr.mgh.harvard.edu/) is an open-source neuroimaging toolkit for processing, analyzing, and visualizing human brain MR images. FS's main command *recon-all* can take several hours to process, so the ability to batch process many files in parallel using clusters, such as ARC is very important to analyze neuroimaging data in a timely manner.

In this tutorial, we will teach you three processing recipes:

1. Batch processing files using the *recon-all* command;

2. Generate a spreadsheet with volumetric measurements from the files you processed using *recon-all*;

3. Convert FS's segmentation masks back to native space and Nift file format.

## Batch processing using the *recon-all* command

In our GitHub repository, we have a slurm script named [https://github.com/rmsouza01/AI2-Lab/blob/main/Cluster/Freesurfer/freesurfer_nifti.slurm](freesurfer_nifti.slurm) that details part of the procedure, such as setting paths and typing the proper FS commands that you want to run.

The main thing for batch processing is creating a text file where each line contains the file path of all the files that we want to process.


![](https://github.com/rmsouza01/AI2-Lab/blob/main/Figures/Wiki/subjects_list.png)


```console
foo@bar:~$ touch subjects_list.txt

foo@bar:~$ ls /work/harris_lab/roberto/Scans/*/*.nii.gz > subjects_list.txt


```

![](https://github.com/rmsouza01/AI2-Lab/blob/main/Figures/Wiki/subjects_list02.png)


