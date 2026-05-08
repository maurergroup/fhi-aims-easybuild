# EasyBuild Config files for various HPC clusters

This repo contains a number of EasyBuild configurations for the different HPC clusters we use in the Maurer group. Feel free to steal / adapt these for your own purposes. 

## Set-up instructions

### 1: Clone FHI-aims from GitLab

FHI-aims is hosted in a private GitLab repository.
First, set up a GitLab account, then email <kokott@fhi-berlin.mpg.de> or <aims-coordinators@fhi-berlin.mpg.de> and ask for access to the GitLab repository.

Once you have been given access, clone the FHI-aims repository: `git clone https://aims-git.rz-berlin.mpg.de/aims/FHIaims.git`.
Alternatively, you can use the download button to download an archive of the source code. 


### 2: Prepare build files

EasyBuild expects the source code to be packaged as a tar archive named `aims.tgz`. If you have made any changes to the source code, make sure you create an archive that includes those changes. 

```bash
cd FHIaims
tar -cvzf ../aims.tgz .
```

Once the archive is created, download the EasyBuild config file for your system of choice to the same directory as your tar archive. 

### 3: Load EasyBuild

Depending on the HPC cluster in question, this is done in different ways. Since the compilation is CPU-intensive, make sure you are working from an interactive job. 
If you are compiling FHI-AIMS with support for GPUs, make sure you are using the same hardware to compile and run the code by choosing the correct partition. 

#### VSC5

Enter an interactive job:
```bash
salloc -n1 -c16 -t 01:00:00 -p zen3_0512 --mem=48G # Change any of these as needed. Installation will take ~40 mins. 
```

Then run the following:
```bash
eessi # Load the European Environment for Scientific Software Installations

module purge # Clear existing loaded modules
module load EESSI-extend/2023.06-easybuild # Load EasyBuild module with EESSI support
```

#### MUSICA

Enter an interactive job:
```bash
salloc salloc -N1 --time=01:00:00 -p zen4_0768 # Change any of these as needed. Installation will take ~15 mins. 
```

Then run the following:
```bash
module load EESSI-extend/2025.06-easybuild # Load EasyBuild module with EESSI support
```

### 4: Install using EasyBuild

This should be the same for every system: 
```bash
eb your_config_file.eb --parallel=$SLURM_NUM_CPUs # Ensures that parallel compilation uses all available CPUs.
```
