# FreeSurfer

[FreeSurfer (FS)](https://surfer.nmr.mgh.harvard.edu/) is an open-source neuroimaging toolkit for processing, analyzing, and visualizing human brain MR images. FS's main command *recon-all* can take several hours to process, so the ability to batch process many files in parallel using clusters, such as ARC is very important to analyze neuroimaging data in a timely manner.

In this tutorial, we will teach you three processing recipes:

1. Batch processing files using the *recon-all* command;

2. Generate a spreadsheet with volumetric measurements from the files you processed using *recon-all*;

3. Convert FS's segmentation masks back to native space and Nift file format.

## Batch processing using the *recon-all* command

In our GitHub repository, we have a slurm script named [https://github.com/rmsouza01/AI2-Lab/blob/main/Cluster/Freesurfer/freesurfer_nifti.slurm](freesurfer_nifti.slurm) that details part of the procedure, such as setting paths and typing the proper FS commands that you want to run.

The main thing for batch processing is creating a text file where each line contains the file path of all the files that we want to process. Let's look at how to do this through the following example illustrating a folder and file structure.

![](https://github.com/rmsouza01/AI2-Lab/blob/main/Figures/Wiki/subjects_list.png)

In the folder **/work/harris_lab/roberto/Scans** we have three subfolders (**GE**, **Philips**, **Siemens**) that contains multiple nifti files to be processed. The commands to create the text file we need are the following:

```console
foo@bar:~$ touch subjects_list.txt

foo@bar:~$ ls /work/harris_lab/roberto/Scans/*/*.nii.gz > subjects_list.txt

```

The *touch* command creates a text file located in the current folder that is named **subjects_list.txt**. Then, the *ls* command list all the files in the subfolders and redirects the output (*>*) to the **subjects_list.txt** that we need to create (see the result below).

![](https://github.com/rmsouza01/AI2-Lab/blob/main/Figures/Wiki/subjects_list02.png)

Now, all we need to do is submit the job to the cluster. Go to the path were the script is located and type into the terminal:

```console
foo@bar:~$ sbatch --array=1-12 freesurfer_nifti.slurm

```


