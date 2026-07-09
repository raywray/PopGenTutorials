---
title: Physalia Course 2026
parent: Tutorials
nav_order: 1
permalink: /tutorials/Physalia_Course_2026/
---

# Physalia Course

# Day 1

## Part I: Intro to Unix and R

### Unix & Bash

**What is Unix?** Unix is an operating system, or the main program that lets a computer run and allows people to interact with it. It organizes files, runs other programs, and manges resoures like memory and processing power. Many modern systems like macOS and Linux are based on Unix ideas.

**What is Bash?** Bash is a program that lets you talk to Unix by typing commands instead of clicking menus. It’s essentially the language of your computer. With Bash, you can run programs, move through files, and perform tasks.

**Starter Commands**

| `cd` | Change directory, lets you move into different folders |
| --- | --- |
| `ls` | List files in the current folder |
| `ls -a` | List all files, including hidden ones that start with a “.” |
| `pwd` | Print working directory. Shows you where you are |
| `mv` | Move or rename files and folders |
| `cp` | Copy files or folders |
| `rm` | Remove (delete) files |
| `mkdir` | Make a new folder |
| `rmdir` | Remove an empty folder |
| `cat` | Print the contents of a file |
| `less` | View a file one page at a time |
| `head` | Show the first few lines of a file |
| `tail` | Show the last few lines of a file |
| `grep` | Search text inside files |
| `wc` | Count words, lines, or characters in a file |
| `sort` | Sort the lines in a file |
| `uniq` | Remove repeated lines |
| `cut` | Pull out specific columns from text |
| `awk` | Process and extract text by columns or rules |
| `sed` | Edit text in files automatically |
| `ctrl` + `C`  | Stop whatever command you just put into the terminal |
| `clear` | Clear the terminal window to look clean |

### Unix Tutorial

1. We are going to practice some unix commands now. Type `pwd` on the prompt line. This will show you were you are on your computer. It should print your home folder
    
    ![Screenshot 2025-08-25 at 11.28.36 AM.png](Physalia%20Course/b6570136-df2e-4afd-8c1f-822c1c140c77.png)
    
2. Next, type `ls` . This will list all folders and files in the current directory. 
    
    ![Screenshot 2025-08-25 at 11.41.01 AM.png](Physalia%20Course/Screenshot_2025-08-25_at_11.41.01_AM.png)
    
3. We’re going to move into the `Documents` folder to see what’s in there. To do that, type `cd Documents` and then `ls` again to list the contents of our new working directory
    
    ![Screenshot 2025-08-25 at 11.42.16 AM.png](Physalia%20Course/Screenshot_2025-08-25_at_11.42.16_AM.png)
    
    1. Notice that the left part of the prompt changed from `user@mycomputer:~$` to `user@mycomputer:~/Documents$` to show that we are now in the `Documents` folder. 
    2. Also, notice that when we entered `ls` this time, nothing was printed. That means that the directory is empty. 
4. Let’s give this directory some contents. Let’s make a new folder in our `Documents` directory called `Lab0_tutorial` with the `mkdir` command:
    
    ```bash
    mkdir Lab0_tutorial
    ```
    
    ![Screenshot 2025-08-25 at 11.45.26 AM.png](Physalia%20Course/Screenshot_2025-08-25_at_11.45.26_AM.png)
    
5. Now, let’s move into our newly created directory (**NOTE:** if you don’t want to type the full name of a folder or file that already exists, you can start typing the name and hit **TAB** to have the system automatically finish out the name):
    
    ```bash
    cd Lab0_tutorial/
    ```
    
    ![Screenshot 2025-08-25 at 11.47.56 AM.png](Physalia%20Course/Screenshot_2025-08-25_at_11.47.56_AM.png)
    
6. Great! Now we’re in our new directory. Now, let’s make an empty bash script and save it as a file using the `touch` command:
    
    ```bash
    touch  myemptyscript.sh
    ```
    
    ![Screenshot 2025-08-25 at 11.49.31 AM.png](Physalia%20Course/Screenshot_2025-08-25_at_11.49.31_AM.png)
    
    When you list out the contents of our directory (`ls`), you can see that it successfully created it! Yay!
    
7. But let’s pretend that we actually don’t want that script there anymore. Let’s delete it: 
    
    ```bash
    rm myemptyscript.sh
    ```
    
    ![Screenshot 2025-08-25 at 11.51.08 AM.png](Physalia%20Course/Screenshot_2025-08-25_at_11.51.08_AM.png)
    
    When I `ls` again, nothing is printed to the screen. That means we successfully deleted it! Great job! 
    
8. Now, let’s create a new file: 
    
    ```bash
    touch hellowor1d.sh
    ```
    
    ![Screenshot 2025-08-25 at 11.57.03 AM.png](Physalia%20Course/Screenshot_2025-08-25_at_11.57.03_AM.png)
    
9. Oh no! We had a typo in that script name! Let’s fix that by renaming the file: 
    
    ```bash
    mv hellowor1d.sh helloworld.sh
    ```
    
    ![Screenshot 2025-08-25 at 11.57.14 AM.png](Physalia%20Course/Screenshot_2025-08-25_at_11.57.14_AM.png)
    
    There we go! That looks better. 
    
10. Now, let’s put a script in that file! We’ll use a command-line editor called `vim` :
    
    ```bash
    vim helloworld.sh
    ```
    
    ![Screenshot 2025-08-25 at 11.58.19 AM.png](Physalia%20Course/Screenshot_2025-08-25_at_11.58.19_AM.png)
    
    This is what it should look like. To edit a file in `vim`, you first need to type `i` to insert text. Do that. The bottom of the screen should now look like this: 
    
    ![Screenshot 2025-08-25 at 11.59.03 AM.png](Physalia%20Course/Screenshot_2025-08-25_at_11.59.03_AM.png)
    
    This means that you are good to type! So now, type this
    
    ```bash
    echo Hello World!
    ```
    
    ![Screenshot 2025-08-25 at 11.59.51 AM.png](Physalia%20Course/Screenshot_2025-08-25_at_11.59.51_AM.png)
    
    To save it, hit the `esc` key and type: `:wq!` and hit `enter`
    
    ![Screenshot 2025-08-25 at 12.00.33 PM.png](Physalia%20Course/Screenshot_2025-08-25_at_12.00.33_PM.png)
    
11. To verify that our script contents saved, let’s print the contents of the file: 
    
    ```bash
    cat helloworld.sh
    ```
    
    ![Screenshot 2025-08-25 at 12.01.40 PM.png](Physalia%20Course/Screenshot_2025-08-25_at_12.01.40_PM.png)
    
12. Yay! It worked! Let’s run the script now
    
    ```bash
    bash helloworld.sh
    ```
    
    ![Screenshot 2025-08-25 at 12.02.25 PM.png](Physalia%20Course/Screenshot_2025-08-25_at_12.02.25_PM.png)
    
    Looks like the script ran successfully! You just created your first bash script! Give yourself a pat on the back 👏
    

---

## Part II: Github & Version Control

**What is version control?** Version control is a system that tracks changes to files so you can see what was changed, go back to earlier versions, and work on projects with others without losing progress.

**What is GitHub?** GitHub is a website where people store and share projects that use version control with Git, making it easy to collaborate and contribute code online.

### GitHub Setup

1. Go to [github.com](https://github.com/) and create an account, if you don’t already have one. Once you do that, your home page should look like this 
    
    ![Screenshot 2025-08-25 at 12.09.23 PM.png](Physalia%20Course/Screenshot_2025-08-25_at_12.09.23_PM.png)
    
2. We’re going to make a new repository, or a new project. Click the green “New” button in the top left corner
    
    ![Screenshot 2025-08-25 at 12.10.16 PM.png](Physalia%20Course/Screenshot_2025-08-25_at_12.10.16_PM.png)
    
3. Name it **PopGen_Lab0** and make sure that the following is selected (Change from “Public” to “Private,” and that the “Add README” is selected). Then hit “Create repository”
    
    ![Screenshot 2025-08-27 at 11.29.29 AM.png](Physalia%20Course/Screenshot_2025-08-27_at_11.29.29_AM.png)
    
    Your screen should now look like this! Well done. 
    
    ![Screenshot 2025-08-27 at 11.29.56 AM.png](Physalia%20Course/Screenshot_2025-08-27_at_11.29.56_AM.png)
    
4. We are now going to put this repo on our machine. To do that, hit the “Code” dropdown to access this menu:
    
    ![Screenshot 2025-08-27 at 11.30.22 AM.png](Physalia%20Course/Screenshot_2025-08-27_at_11.30.22_AM.png)
    
    Now, click the copy button to the right of the HTTPS link:
    
    ![Screenshot 2025-08-25 at 12.20.10 PM.png](Physalia%20Course/Screenshot_2025-08-25_at_12.20.10_PM.png)
    
    This will copy that link to your clipboard
    
5. Navigate back to your  terminal
    1. You should still be in your `Lab0_tutorial` folder, so navigate out of that back to your `home` directory by typing `cd`
6. Navigate back into your `Documents` folder: 
    
    ```bash
    cd Documents
    ```
    
7. We are now going to clone that repo we just created in GitHub here:
    
    ```bash
    git clone [link_to_repo]
    ```
    
    ![Screenshot 2025-08-27 at 11.32.25 AM.png](Physalia%20Course/Screenshot_2025-08-27_at_11.32.25_AM.png)
    
    It will prompt you to sign in. Do that. 
    
    The new repo should now show up when you type `ls` ! Yay this means that you successfully cloned! 
    
    ![Screenshot 2025-08-27 at 11.33.10 AM.png](Physalia%20Course/Screenshot_2025-08-27_at_11.33.10_AM.png)
    
8. Let’s move into this repo
    
    ```bash
    cd PopGen_Lab0
    ```
    
    ![Screenshot 2025-08-27 at 11.34.02 AM.png](Physalia%20Course/Screenshot_2025-08-27_at_11.34.02_AM.png)
    
    The only file in here is a [`README.md`](http://README.md) — this is used as an instruction manual for the project. We can ignore this for now. 
    
9. Let’s create that hello world script again to add to our repo. 
    
    ```bash
    touch helloworld.sh
    ```
    
    ```bash
    vim helloworld.sh
    echo Hello World!
    ```
    
    Remember to save! `esc` + `:wq!` + `enter`
    
10. Now when you list the contents of our repo, you should see both scripts. 
    
    ![Screenshot 2025-08-27 at 11.34.43 AM.png](Physalia%20Course/Screenshot_2025-08-27_at_11.34.43_AM.png)
    
11. So this is now saved locally on your machine, but we want it saved to github too so that we can access it from whatever computer we want to. Kind of like saving something on your computer to Google drive. We do that with the following commands:
    
    **Add all changed files to the stage** 
    
    ```bash
    git add . 
    ```
    
    **Commit your changes**
    
    ```bash
    git commit -m "this is my first commit!"
    ```
    
    **Push changes to github**
    
    ```bash
    git push
    ```
    
12. You can refresh your github page and you should see the [`helloworld.sh`](http://helloworld.sh) script added with the commit message! 
    
    ![Screenshot 2025-08-27 at 11.35.40 AM.png](Physalia%20Course/Screenshot_2025-08-27_at_11.35.40_AM.png)
    

---

## Part III: Conda

**What is Conda?** Conda is a package and environment manager that makes it easy to install software and manage dependencies. It allows users to create isolated environments so different projects can use different versions of tools without conflict. Conda is like having different rooms in a house, each decorated and furnished in its own style. One room might have the latest furniture, another might keep older pieces that still fit perfectly, and you can walk into whichever room you need without rearranging the others.

**Why do we use Conda?** We use conda to easily install software and manage dependencies without conflicts. It also lets us keep separate environments so projects with different requirements can run smoothly side by side.

### Conda Tutorial

**Set up Miniconda**

1. Download the latest Miniconda 3 and install into your home directory (`cd` to get back home if not already there):
    
    ```bash
    wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
    ```
    
    ```bash
    bash Miniconda3-latest-Linux-x86_64.sh -b
    ```
    
2. If conda is not yet in your path (this is your first time installing it) then add it to your path by calling:
    
    ```bash
    ~/miniconda3/condabin/conda init
    ```
    
3. Close your web shell and reopen it

**Create a working environment**

1. Best practice is to not install packages in base env, so let’s create a new environment
    
    ```bash
    conda create -n popgen_tutorial_env -y
    ```
    
    ```bash
    conda activate popgen_tutorial_env
    ```
    
2. Now, we need to add different “channels,” or places where we can download packages
    
    ```bash
    conda config --add channels conda-forge
    ```
    
    ```bash
    conda config --set channel_priority true
    ```
    
3. Let’s install some useful packages
    
    ```bash
    conda install pandas -y
    ```
    
    And we can install multiple packages all at once
    
    ```bash
    conda install matplotlib seaborn -y
    ```
    
4. Let’s check to make sure that these packages installed
    
    ```bash
    conda list
    ```
    
    Look through the output to find `pandas`, `matplotlib`, and `seaborn` ! Good job!
    

### Useful Conda Commands

**Get list of all conda environments**

`conda info --envs`

**Get list of all imported packages**

`conda list`

### Mamba

**What is mamba?** Conda is the standard package and environment manager. Mamba is a faster reimplementation that works with the same commands. You can use either, but mamba is usually quicker at solving dependencies and installing software.

**Example with conda**

```bash
conda install samtools
```

**The same command with mamba**

```bash
mamba install samtools
```

### Mamba Installation

**Download the installer**

```bash
wget -O Miniforge3.sh "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
```

**Run the installer**

```bash
bash Miniforge3.sh
```

It will ask you where to install. The default is usually `~/miniforge3`

**Activate conda**

```bash
source ~/miniforge3/etc/profile.d/conda.sh
```

**Initialize your shell** (so that you don’t have to run that source command every time)

```bash
mamba shell init
```

Then close and reopen the Window Shell

**Check if mamba is available**

By default, Miniforge comes with `conda`. To install `mamba` in the base environment:

```bash
conda install mamba -n base -c conda-forge -y
```

**Close and reopen the terminal**

**Test the mamba installation**

```bash
mamba --version
```

---

## Part IV: Variant Calling Tutorial

**What is variant calling?** Variant calling is the process of identifying differences in DNA sequences, such as single nucleotide changes, insertions, or deletions, by comparing sequencing data to a reference genome. It is a key step in analyzing genetic variation for research and medical applications.

**How does it work?** Variant calling is usually done by aligning sequencing reads to a reference genome, then using algorithms to detect positions where the reads differ from the reference. Tools like SNPArcher apply statistical models and filtering steps to distinguish true genetic variants from sequencing errors.

We will walk through a short variant calling tutorial, using ecoli data. We will also encounter [snakemake](https://snakemake.readthedocs.io/en/stable/) in this tutorial. Shortly, snakemake is a workflow management system that lets you write reproducible data analysis pipelines using simple Python-based rules for how files are created from other files.

We will be loosely following the tutorial linked [here](https://github.com/harvardinformatics/snpArcher/blob/main/docs/examples.md). 

### Environment Setup

1. Make a new directory called `snparcher_tutorial`
    1. The full path should be this (so inside that github repo we made earlier): `/home/exouser/Documents/PopGen_Lab0/snparcher_tutorial`
    
    ```bash
    mkdir snparcher_tutorial
    cd snparcher_tutorial
    ```
    
2. Create a conda environment with mamba
    
    ```bash
    mamba create -c conda-forge -c bioconda -n snparcher "snakemake>=8" "python==3.11.4" -y
    mamba activate snparcher
    ```
    
    <aside>
    ❗
    
    You must reactivate the environment every time you close and open up the terminal. 
    
    </aside>
    
3. Clone the [snpArcher github repo](https://github.com/harvardinformatics/snpArcher) 
    
    ```bash
    git clone https://github.com/harvardinformatics/snpArcher.git
    ```
    

### Tutorial

**Directory Setup**

We want to set them up in a way that is organized and clear, like the following: 

```bash
.
├── snpArcher
├── project_1/
│   ├── config/
│   │   ├── config.yaml
│   │   └── samples.csv
│   ├── data
│   └── results
└── project_2/
    ├── config/
    │   ├── config.yaml
    │   └── samples.csv
    └── data
```

1. Let’s create a directory called `projects` (this will be outside of the `snpArcher` repo we just cloned, but right next to it, so the full path should be `/home/exouser/Documents/PopGen_Lab0/snparcher_tutorial/projects`). 
    
    ```bash
    mkdir projects
    ```
    
2. Let’s create a new directory for this project, called `ecoli_test`
    
    ```bash
    mkdir projects/ecoli_test
    ```
    

**Import Data**

We will be using sample data from snpArcher. 

1. Let’s add that to our project! It exists at `~/snpArcher/.test/ecoli/data` (you should be in the `/home/exouser/Documents/PopGen_Lab0/snparcher_tutorial` ) folder
    
    ```bash
    cp -r snpArcher/.test/ecoli/data projects/ecoli_test 
    ```
    
2. Let’s take a look at what’s in here
    
    ```bash
    ls projects/ecoli_test/data/
    ```
    
    That will show:
    
    ```bash
    local_fastq  local_genome
    ```
    
    Let’s look in the `local_fastq` directory 
    
    ```bash
    ls projects/ecoli_test/data/local_fastq/
    ```
    
    You should see the following:
    
    ```bash
    my_sample1_1.fastq.gz  my_sample2_1.fastq.gz
    my_sample1_2.fastq.gz  my_sample2_2.fastq.gz
    ```
    
    There are 4 `fastq` files here: 2 sequences for 2 samples. We will use the data here for our variant calling pipeline. 
    
    Additionally, there is one file in our `local_genome` directory—**this is the reference genome.**
    

**Sample sheet setup**

In order to determine what outputs to create, snpArcher requires sample sheet file. This comma-separated file (`csv`) contains the required sample metadata about your samples in order to run the workflow. 

Example Sample Sheet

```bash
BioSample,LibraryName,Run,fq1,fq2,lat,long
bird_1,bird_1_lib,1,/storage/data/bird_1_R1.fq.gz,/storage/data/bird_1_R2.fq.gz,-8.758119,-36.280061
bird_2,bird_2_lib,2,/storage/data/bird_2_R1.fq.gz,/storage/data/bird_2_R2.fq.gz,-72.336165,35.751903
bird_3,bird_3_lib,3,/storage/data/bird_3_R1.fq.gz,/storage/data/bird_3_R2.fq.gz,-11.874137,-5.382251
bird_4,bird_4_lib,4,/storage/data/bird_4_R1.fq.gz,/storage/data/bird_4_R2.fq.gz,-73.235723,-145.261219
bird_5,bird_5_lib,5,/storage/data/bird_5_R1.fq.gz,/storage/data/bird_5_R2.fq.gz,88.08701,-52.658705
bird_6,bird_6_lib,6,/storage/data/bird_6_R1.fq.gz,/storage/data/bird_6_R2.fq.gz,69.640536,-12.971862
bird_7,bird_7_lib,7,/storage/data/bird_7_R1.fq.gz,/storage/data/bird_7_R2.fq.gz,18.608941,-100.485774
bird_8,bird_8_lib,8,/storage/data/bird_8_R1.fq.gz,/storage/data/bird_8_R2.fq.gz,-36.570632,-102.38721
bird_9,bird_9_lib,9,/storage/data/bird_9_R1.fq.gz,/storage/data/bird_9_R2.fq.gz,-88.592265,157.406505
bird_10,bird_10_lib,10,/storage/data/bird_10_R1.fq.gz,/storage/data/bird_10_R2.fq.gz,40.106437,-58.649016
```

Description of Columns

| **Field** | **Description** |
| --- | --- |
| **BioSample** | The name of the sample. This will be the sample name in the final VCF |
| **LibraryName** | LibraryID for sample, this can be the same or different than BioSample |
| **Run** | The SRR for the sample, if applicable. If not, must be some **unique** value. It is often the lane number if samples are sequenced on multiple lanes. |
| **refGenome** | Reference genome accession, if applicable. *See note* |
| **refPath** | Path to local reference genome, if applicable. *See note* |
| **BioProject** | If applicable. Otherwise any value is acceptable. |
| **fq1** | Optional if no SRR value in Run. Path to read 1 for sample |
| **fq2** | Optional if no SRR value in Run. Path to read 2 for sample |
| **SampleType** | Optional. Triggers postproccesing module. Accepted values are ‘include’ or ‘exclude’ |
| **lat** | Optional. Decimal latitude for sample, required to generate map in QC dashboard. |
| **long** | Optional. Decimal longitude for sample, required to generate map in QC dashboard. |

Let’s create our sample sheet for our data:

1. (Assuming you are still in `~/Documents/PopGen_Lab0/snparcher_tutorial`) Create a file called `ecoli_samples.csv`
    
    ```bash
    touch projects/ecoli_test/ecoli_samples.csv
    ```
    
2. Using `vim`, copy and paste the following information:
    
    ```bash
    BioSample,LibraryName,refGenome,Run,Organism,BioProject,fq1,fq2,refPath
    SAMN12676327,EK7.12,GCA_000008865.2,SRR10058855,Escherichia coli,PRJNA563564,data/local_fastq/my_sample1_1.fastq.gz,data/local_fastq/my_sample1_2.fastq.gz,data/local_genome/local_genome.fna.gz
    SAMN12676342,EK7.30,GCA_003018455.1,SRR10058838,Escherichia coli,PRJNA563564,data/local_fastq/my_sample2_1.fastq.gz,data/local_fastq/my_sample2_2.fastq.gz
    ```
    
    You can see that we’ve added the path for the reference genome here in the last column `refPath`
    

Great! Now the sample sheet is ready to go. 

**Config file setup**

Now that we’ve organized our project and created the sample sheet, we need to create a `config.yaml`file. This file controls the main options for controlling snpArcher’s outputs. This example will mostly default options; this will configure snpArcher to perform variant calling using GATK with the scatter-by-intervals approach. 

1. Let’s copy the `config.yaml` template from snpArcher
    
    ```bash
    cp -r snpArcher/config/ projects/ecoli_test/ 
    ```
    
2. Let’s also copy a resources config in here too
    
    ```bash
    cp snpArcher/.test/ecoli/config/resources.yaml projects/ecoli_test/config
    ```
    
3. Print the contents of the `config.yaml` to familiarize yourself with its structure
    
    ```bash
    cat projects/ecoli_test/config/config.yaml
    ```
    
4. Use `vim` to change the following:
    
    ```bash
    ##############################
    # Variables you need to change
    ##############################
    
    samples: "ecoli_samples.csv" # <---This is changed
    resource_config: "config/resources.yaml" # <---This line is added
    final_prefix: "ecoli_test" # <---This is changed
    ...
    sentieon_lic: ".lic" # <---This is changed
    ...
    trackhub_email: "your_email@email.com" #<---Change this to your email
    ...
    ##############################
    # Variables you *might* need to change
    ##############################
    ...
    num_gvcf_intervals: 3 # <---Change from 50
    db_scatter_factor: 0.15 # Scatter factor for calculating number of intervals to create for genomics db generation. (scatter_factor * num_samples * num_gvcf_intervals) gives us number of db intervals to create. Reccomend <1
    ploidy: 1 # <---Change from 2
    ...
    ########################################
    ## coverage thresholds ##
    ########################################
    ...
    cov_threshold_upper: 50000 # <---Change from 10000
    ```
    

**Profile Setup**

Snakemake uses profile [YAML](https://www.redhat.com/en/topics/automation/what-is-yaml) files to specify commonly used command line arguments, so you don't have to remember all of the arguments you need. 

1. Let’s create our profile by copying the template from the snpArcher tutorial
    
    ```bash
    cp -r snpArcher/workflow-profiles/ projects/ecoli_test
    ```
    
    The profile also enables you to specify the compute resources any of snpArcher's [rules](https://snakemake.readthedocs.io/en/stable/snakefiles/rules.html) can use. This is done via the YAML keys `default-resources`, `set-resources`, and `set-threads`. `default-resources` will apply to all rules, and `set-resources` can be applied to individual rules, overriding what the default was set to. 
    
2. Let’s take a look at the profile
    
    ```bash
    cat projects/ecoli_test/workflow-profiles/default/config.yaml
    ```
    
    The beginning should look like this
    
    ```bash
    use-conda: True
    
    # These resources will be applied to all rules. Can be overriden on a per-rule basis below.
    default-resources:
      mem_mb: attempt * 16000
      mem_mb_reduced: (attempt * 16000) * 0.9 # Mem allocated to java for GATK rules (tries to prevent OOM errors)
      # Uncomment and edit following options for slurm execution:
      # slurm_partition: ""
      # slurm_account: # Same as sbatch -A. Not all clusters use this.
      # runtime: 720 # In minutes
    
    # Control number of threads each rule will use.
    set-threads:
      # Mappability
      genmap: 1
      ...
    ```
    
3. We aren’t going to adjust anything here for this tutorial, but in the future when you run variant calling on a super computer, it will be nice to tweak the settings here

**Commit changes**

Before we run the workflow, let’s commit our changes to github. It’s good practice to commit early and often.

1. Make sure that you are in the root dir of the project
    
    ```bash
    cd ~/Documents/PopGen_Lab0
    ```
    
2. Check the status of changes (this will tell you what has changed since you last committed
    
    ```bash
    git status
    ```
    
    You should see the following:
    
    ```bash
    On branch main
    Your branch is up to date with 'origin/main'.
    
    Untracked files:
      (use "git add <file>..." to include in what will be committed)
    				snparcher_tutorial/
    
    nothing added to commit but untracked files present (use "git add" to track)
    ```
    
    This shows us that the folder `snparcher_tutorial` has changed since last commit (which is true!)
    
3. Add all changed files to the stage
    
    ```bash
    git add . 
    ```
    
    <aside>
    ❗
    
    The `.` means that it will add ALL changed files to the stage. If you don’t want to stage all files for a commit, you can specify each of their names.
    
    </aside>
    
    1. You might see a message like this: 
        
        ```bash
        warning: adding embedded git repository: snparcher_tutorial/snpArcher
        hint: You've added another git repository inside your current repository.
        hint: Clones of the outer repository will not contain the contents of
        hint: the embedded repository and will not know how to obtain it.
        hint: If you meant to add a submodule, use:
        hint: 
        hint: git submodule add <url> snparcher_tutorial/snpArcher
        hint: 
        hint: If you added this path by mistake, you can remove it from the
        hint: index with:
        hint: 
        hint: git rm --cached snparcher_tutorial/snpArcher
        hint: 
        hint: See "git help submodule" for more information.
        ```
        
        We want to add the `snpArcher` repo as a submodule (meaning we want the most updated version of it each time, not just a copy of the current version), so we will do that with the following command 
        
        ```bash
        git rm -f --cached snparcher_tutorial/snpArcher
        git submodule add https://github.com/harvardinformatics/snpArcher.git snparcher_tutorial/snpArcher
        git commit -m "Adds snpArcher as submodule, adds results of snpArcher ecoli test"
        ```
        
        And do this just for a sanity check
        
        ```bash
        git status
        ```
        
4. Push your changes
    
    ```bash
    git push
    ```
    

**Running the workflow**

We are now ready to run the pipeline! Let’s get back into our working dir:

```bash
cd snparcher_tutorial
```

Now, let’s first do a dry run to make sure that everything looks good to go:

```bash
snakemake -d projects/ecoli_test \
	--snakefile snpArcher/workflow/Snakefile \
	--cores 1 \
	--profile projects/ecoli_test/workflow-profiles/default/ \
	--configfile projects/ecoli_test/config/config.yaml \
	--dry-run
```

That successfully completed! Let’s run the real thing now:

```bash
snakemake -d projects/ecoli_test \
	--snakefile snpArcher/workflow/Snakefile \
	--cores 1 \
	--profile projects/ecoli_test/workflow-profiles/default/ \
	--configfile projects/ecoli_test/config/config.yaml
```

<aside>
❗

This should take ~5 min to complete

</aside>

**Results**

The goal of variant calling tools is to produce a `.vcf` file that we can use for our pop gen analyses. Let’s take a look at what snpArcher produced: 

```bash
ls projects/ecoli_test/results
```

That should show this: 

```bash
GCA_000008865.2  GCA_003018455.1
```

These are each folders for the 2 reference genomes that we used in our calling pipeline. Let’s dig into one:

```bash
ls projects/ecoli_test/results/GCA_000008865.2
```

```bash
bams       ecoli_test_raw.vcf.gz.tbi  gvcfs_norm
callable_sites       filtered_fastqs  interval_gvcfs
data       genmap  intervals
ecoli_test_callable_sites.bed  genmap_index  summary_stats
ecoli_test_raw.vcf.gz       genomics_db_import
```

There’s lots of output here, but the important file is the `ecoli_test_raw.vcf.gz`. That’s our variant calling file! Here’s what the top of it looks like:

```bash
##fileformat=VCFv4.2
##FILTER=<ID=PASS,Description="All filters passed">
...
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO	FORMAT	SAMN12676327
BA000007.3	118539	.	A	G	32.98	.	AC=1;AF=1;AN=1;DP=2;FS=0;MLEAC=1;MLEAF=1;MQ=60;QD=16.49;SOR=0.693	GT:AD:DP:GQ:PL	1:0,2:2:49:49,0
BA000007.3	118563	.	C	T	32.98	.	AC=1;AF=1;AN=1;DP=2;FS=0;MLEAC=1;MLEAF=1;MQ=60;QD=16.49;SOR=0.693	GT:AD:DP:GQ:PL	1:0,2:2:49:49,0
BA000007.3	279188	.	A	G	32.98	.	AC=1;AF=1;AN=1;DP=2;FS=0;MLEAC=1;MLEAF=1;MQ=60;QD=16.49;SOR=0.693	GT:AD:DP:GQ:PL	1:0,2:2:49:49,0
BA000007.3	279223	.	C	A	62.98	.	AC=1;AF=1;AN=1;DP=2;FS=0;MLEAC=1;MLEAF=1;MQ=60;QD=31.49;SOR=0.693	GT:AD:DP:GQ:PL	1:0,2:2:79:79,0
BA000007.3	279225	.	T	C	62.98	.	AC=1;AF=1;AN=1;DP=2;FS=0;MLEAC=1;MLEAF=1;MQ=60;QD=31.49;SOR=0.693	GT:AD:DP:GQ:PL	1:0,2:2:79:79,0
BA000007.3	453256	.	A	G	73.98	.	AC=1;AF=1;AN=1;DP=2;FS=0;MLEAC=1;MLEAF=1;MQ=60;QD=30.62;SOR=0.693	GT:AD:DP:GQ:PL	1:0,2:2:90:90,0
BA000007.3	453262	.	C	T	73.98	.	AC=1;AF=1;AN=1;DP=2;FS=0;MLEAC=1;MLEAF=1;MQ=60;QD=28.17;SOR=0.693	GT:AD:DP:GQ:PL	1:0,2:2:90:90,0
BA000007.3	453293	.	T	C	32.98	.	AC=1;AF=1;AN=1;DP=2;FS=0;MLEAC=1;MLEAF=1;MQ=60;QD=16.49;SOR=0.693	GT:AD:DP:GQ:PL	1:0,2:2:49:49,0
BA000007.3	645335	.	T	C	32.98	.	AC=1;AF=1;AN=1;DP=2;FS=0;MLEAC=1;MLEAF=1;MQ=60;QD=16.49;SOR=0.693	GT:AD:DP:GQ:PL	1:0,2:2:49:49,0
BA000007.3	645374	.	C	T	73.98	.	AC=1;AF=1;AN=1;DP=2;FS=0;MLEAC=1;MLEAF=1;MQ=60;QD=26.8;SOR=0.693	GT:AD:DP:GQ:PL	1:0,2:2:90:90,0
...
```

To learn more about the format of a vcf file, see [here](https://genomoncology.com/blog/what-is-a-variant-call-format-vcf-file/).

This finishes the intro to variant calling! Now, you’ve just created your very own `.vcf` with real ecoli data! Well done!

**Commit Changes to Github**

The final step is for us to commit our changes to our github! 

1. Make sure that you are in the root dir of the project
    
    ```bash
    cd ~/Documents/PopGen_Lab0
    ```
    
2. Check the status of changes (this will tell you what has changed since you last committed)
    
    ```bash
    git status
    ```
    
    You should see the following:
    
    ```bash
    On branch main
    Your branch is up to date with 'origin/main'.
    
    Untracked files:
      (use "git add <file>..." to include in what will be committed)
    snparcher_tutorial/projects/ecoli_test/.snakemake/conda/020f7b25c0cbbb5715478ad3972a6c91_.env_setup_done
    snparcher_tutorial/projects/ecoli_test/.snakemake/conda/020f7b25c0cbbb5715478ad3972a6c91_.yaml
    snparcher_tutorial/projects/ecoli_test/.snakemake/conda/020f7b25c0cbbb5715478ad3972a6c91_/
    snparcher_tutorial/projects/ecoli_test/.snakemake/conda/194f13b4f53455fbdd8bd4c085041dfe_.env_setup_done
    snparcher_tutorial/projects/ecoli_test/.snakemake/conda/194f13b4f53455fbdd8bd4c085041dfe_/
    snparcher_tutorial/projects/ecoli_test/.snakemake/conda/7729eb48f83f02fb275493afc4a5bb79_.env_setup_done
    snparcher_tutorial/projects/ecoli_test/.snakemake/conda/7729eb48f83f02fb275493afc4a5bb79_/
    snparcher_tutorial/projects/ecoli_test/.snakemake/conda/c24406e3cdd2268346435ed04a48de02_.env_setup_done
    snparcher_tutorial/projects/ecoli_test/.snakemake/conda/c24406e3cdd2268346435ed04a48de02_.yaml
    snparcher_tutorial/projects/ecoli_test/.snakemake/conda/c24406e3cdd2268346435ed04a48de02_/
    snparcher_tutorial/projects/ecoli_test/.snakemake/conda/cc8713643f1f97026c26de34358acdbd_.env_setup_done
    snparcher_tutorial/projects/ecoli_test/.snakemake/conda/cc8713643f1f97026c26de34358acdbd_.yaml
    snparcher_tutorial/projects/ecoli_test/.snakemake/conda/cc8713643f1f97026c26de34358acdbd_/
    snparcher_tutorial/projects/ecoli_test/.snakemake/conda/d8ea7a09e3ff78c0babea0f721585032_.env_setup_done
    snparcher_tutorial/projects/ecoli_test/.snakemake/conda/d8ea7a09e3ff78c0babea0f721585032_.yaml
    snparcher_tutorial/projects/ecoli_test/.snakemake/conda/d8ea7a09e3ff78c0babea0f721585032_/
    snparcher_tutorial/projects/ecoli_test/.snakemake/log/2025-08-27T184747.525177.snakemake.log
    snparcher_tutorial/projects/ecoli_test/.snakemake/metadata/
    snparcher_tutorial/projects/ecoli_test/benchmarks/
    snparcher_tutorial/projects/ecoli_test/logs/
    snparcher_tutorial/projects/ecoli_test/results/
    
    nothing added to commit but untracked files present (use "git add" to track)
    ```
    
3. We don’t want to commit any of that `.snakemake/` stuff because that’s just build outputs and Snakemake dirs that we don’t need
    
    ```bash
    echo ".snakemake/" >> .gitignore
    ```
    
4. Add all changed files to the stage
    
    ```bash
    git add . 
    ```
    
5. Commit
    
    ```bash
    git commit -m "adds results for ecoli_test"
    ```
    
6. Push your changes
    
    ```bash
    git push
    ```
    

---

## Part IV: Estimation of population genetic summary statistics

Today, we will play with a dataset comprising wolves. In the original study by Rutledge et al., 2015 ([https://doi.org/10.1098/rsbl.2015.0303](https://doi.org/10.1098/rsbl.2015.0303)), the authors look at population genetic structure in wolves and coyotes from North America using a large RADseq based dataset. Their results provide evidence of a unique structured population of Eastern wolves, as well as reject hybrid origins of eastern coyotes. 

![Screenshot 2026-03-24 at 1.12.51 PM.png](Physalia%20Course/d42d072c-8c30-4d20-886d-f519635cbc87.png)

We are going to see if we can replicate these results on our own today using their publicly available dataset:

[https://doi.org/10.5061/dryad.pr318](https://doi.org/10.5061/dryad.pr318)

## Download Dataset

Create a new folder, call it “wolves”, cd into that folder

```bash
 mkdir Documents/Lab4
 cd Documents/Lab4
 mkdir wolves
 cd wolves
```

Then open Google Chrome inside your machine , then go to the above [Dryad link](https://doi.org/10.5061/dryad.pr318), click on “September 7, 2017” on the right panel, and **download ONLY the file titled “Meta…zip”,** which is 11.73 MB. Please don’t download any of the other files! Those contain raw sequencing data, which is why they’re gigantic.

To check to make sure you have the right file, you should see this when you type `ls` :

```bash
doi_10_5061_dryad_pr318__v20170907.zip
```

** you may have to move the file from your `~/Downloads` folder into your `~/Documents/Lab4/wovles` folder if you don’t see it

Let’s go ahead and unzip this download `.zip` file so we can extract the Meta stuff:

```bash
unzip doi_10_5061_dryad_pr318__v20170907.zip
```

Now, unzip this file in the `wolves` folder:

```bash
mv Meta*.zip wolves.zip
unzip wolves.zip
mv TrentU_VCF_histring_all_vs_1051.txt wolves.vcf
```

This should save it as a VCF file (since it’s otherwise saved as a TXT file). Now explore this VCF file using the `grep`, `head`/`tail` commands. 

<aside>
<img src="https://app.notion.com/icons/help-alternate_red.svg" alt="https://app.notion.com/icons/help-alternate_red.svg" width="40px" />

What do you notice? How many individuals are there in this dataset? How many SNP loci?

</aside>

One thing that will become an issue for running PLINK later on is that there are several `_` characters in the names of the wolves in the VCF file. So a little unix shell magic will solve this issue (I will explain what these actions are doing, so you are not lost!):

```bash
sed -i 's/TrentUniversity_Wolf_//g' wolves.vcf
sed -i ' s/_sequence_1_pileup\.txt//g' wolves.vcf
sed -i ' s/RADid_[0-9]*_depth_[0-9]*/0/g' wolves.vcf
```

## Replicate Paper’s Analyses

Now we are going to “replicate” the analyses from the paper but using just a few loci (for ease of running during the class time). Note that the dataset provided to us as a VCF file has already been filtered for bi-allelic loci, and other common conditions (please refer to the Supplementary Materials file from the paper that I’ve uploaded to your Canvas page). Let’s first go ahead and subsample this VCF file using vcftools to obtain only the first 1000 loci. To do this, notice that the first 17 lines contain some metadata, so let’s basically use the head function to sample just the first 1017 lines and save it into a separate file:

```bash
head -1017 wolves.vcf > wolves_1000loci.vcf
```

### Install PLINK

First things first, we’re going to have to convert the VCF file into a format that can be read by other tools such as MULTICLUST and ADMIXTURE. Install Plink 1.9 in your tools folder, which we will utilize to convert the VCF file into various formats - to do this:

```bash
cd ~/Documents/Tools
wget https://s3.amazonaws.com/plink1-assets/plink_linux_x86_64_20220402.zip
unzip plink_*.zip
```

We need to set the path to this location (unfortunately!). So to do that:

```bash
pwd 
echo 'export PATH="$HOME/Documents/Tools:$PATH"' >> ~/.bashrc
source ~/.bashrc
cd
plink
```

### Running PLINK

Now move to the folder where you have your wolves VCF file. 

```bash
cd ~/Documents/Lab4/wolves
```

To convert the `wolves.vcf` into a format that can be read by MULTICLUST:

```bash
plink --vcf wolves_1000loci.vcf --recode structure --allow-extra-chr --out wolves.str
mv wolves.str.recode.strct_in wolves.str
#I just renamed the output from PLINK to wolves.str to make things a bit easier
```

### Install MULTICLUST

Now we are going to install MULTICLUST - recall that the process for this is the same as anything else from GitHub: 

```bash
cd ~/Documents/Tools
git clone https://github.com/arunsethuraman/multiclust.git
cd multiclust
make
```

Set the path:

```bash
pwd 
echo 'export PATH="$HOME/Documents/Tools/multiclust:$PATH"' >> ~/.bashrc
source ~/.bashrc
cd
multiclust -h
```

<aside>
<img src="https://app.notion.com/icons/help-alternate_red.svg" alt="https://app.notion.com/icons/help-alternate_red.svg" width="40px" />

What are the many options implemented in MULTICLUST? I will help us parse through this. 

</aside>

### Running MULTICLUST

Now let’s run MULTICLUST!

This will run estimation of structure on this dataset with K = 2 subpopulations, under the admixture model

```bash
cd ~/Documents/Lab4/wolves
multiclust -f wolves.str -k 2 -a 
```

Now if we want to speed this up a bit using some of the acceleration methods

```bash
multiclust -f wolves.str -k 2 -a -s 3
```

Let’s run this across different K values:

```bash
multiclust -f wolves.str -k 1 -a -s 3 -n 1
multiclust -f wolves.str -k 3 -a -s 3 -n 1
multiclust -f wolves.str -k 4 -a -s 3 -n 1
```

Let’s try and find the “best” fitting K model

```bash
grep AIC *.txt
grep BIC *.txt 
```

You should get output that looks like this: 

```bash
wolves.str.admix.K=1.out.txt:AIC = 30462.052428
wolves.str.admix.K=2.out.txt:AIC = 28346.340787
wolves.str.admix.K=3.out.txt:AIC = 28526.685155
wolves.str.admix.K=4.out.txt:AIC = 29472.996602
wolves.str.admix.K=1.out.txt:BIC = 31417.748134
wolves.str.admix.K=2.out.txt:BIC = 30271.896825
wolves.str.admix.K=3.out.txt:BIC = 31422.101526
wolves.str.admix.K=4.out.txt:BIC = 33338.273305
```

This seems to suggest that the lowest AIC/BIC (best supporting model) occurs at K=2 (because that’s the **lowest value**). So let’s go ahead and plot what K=2 looks like with these wolves! 

Specifically, let’s take a look at this file that’s named `wolves.str_admix_indivq_2.indivq`. This file contains the admixture proportions for each one of the wolves. Let’s read this file into R and plot the admixture proportions as a stacked barplot. Let’s do some Unix magic to make it easy to plot these:

```bash
cat wolves.str_admix_indivq_2.indivq | awk '{print $6"\t"$7}' > k2q
cat wolves.str_admix_indivq_3.indivq | awk '{print $6"\t"$7"\t"$8}' > k3q
```

So go ahead and open `R` by typing `R` and hitting enter in the terminal.

**** if R is not installed, run this:** 

```bash
sudo apt install r-base-core
```

Now read the output files:

```r
k2<-read.table("wolves.str_admix_indivq_2.indivq")
print(k2)
k2q<-read.table("k2q")
rownames(k2q)<-c(k2$V2)
print(k2q)

k3<-read.table("wolves.str_admix_indivq_3.indivq")
print(k3)
k3q<-read.table("k3q")
rownames(k3q)<-c(k3$V2)
print(k3q)
```

To plot the results:

```r
pdf("k2.pdf", width = 10, height = 6)

par(mar = c(10, 4, 4, 1))
barplot(as.matrix(t(k2q)),
        col = rainbow(2),
        xlab = "Individuals",
        ylab = "Ancestry Proportions",
        las = 2)

dev.off()
```

![Screenshot 2026-03-24 at 1.48.41 PM.png](Physalia%20Course/Screenshot_2026-03-24_at_1.48.41_PM.png)

```r
pdf("k3.pdf", width = 10, height = 6)

par(mar=c(10, 4, 4, 1))
barplot(as.matrix(t(k3q)),
	col=rainbow(3),
	xlab="Individuals",
	ylab="Ancestry Proportions",las=2)
	
dev.off()
```

![Screenshot 2026-03-24 at 1.49.31 PM.png](Physalia%20Course/Screenshot_2026-03-24_at_1.49.31_PM.png)

| Sample ID | Canis Type | Location | Latitude | Longitude |
| --- | --- | --- | --- | --- |
| CAN001024 | Gray Wolf | Northwest Territories | 62.518022 | -114.3663 |
| CAN001051 | Gray Wolf | Northwest Territories | 62.446324 | -114.49814 |
| CAN001055 | Gray Wolf | Northwest Territories | 62.415816 | -114.43634 |
| DB179893 | Gray Wolf | Alberta | 52.867472 | -117.97806 |
| CAN002356 | Western Coyote | Saskatchewan | 50.733848 | -109.04892 |
| CAN002360 | Western Coyote | Saskatchewan | 50.864044 | -106.82419 |
| CAN002369 | Western Coyote | Saskatchewan | 50.863178 | -104.95926 |
| CAN004255 | Eastern Wolf | Ontario - APP | 45.496133 | -78.429533 |
| CAN004534 | Eastern Wolf | Ontario - APP | 45.580231 | -78.390554 |
| DB179508 | Eastern Wolf | Ontario - APP | 45.99335 | -78.26558 |
| DB179509 | Eastern Wolf | Ontario - APP | 45.33048 | -78.95967 |
| CAN004210 | Eastern Coyote | Ontario - Southern | 44.200463 | -81.149188 |
| CAN004216 | Eastern Coyote | Ontario - Southern | 44.061691 | -80.653732 |
| CAN004232 | Eastern Coyote | Ontario - Southern | 44.108311 | -80.556987 |
| CAN004172 | Great Lakes-Boreal Wolf | Ontario - Northern | 49.087152 | -91.53408 |
| CAN004186 | Great Lakes-Boreal Wolf | Ontario - Northern | 49.766775 | -86.460085 |
| CAN004243 | Great Lakes-Boreal Wolf | Ontario - Northern | 49.217126 | -80.723843 |

Let’s spend some time comparing our results with those of the Rutledge et al., study. 

<aside>
<img src="https://app.notion.com/icons/help-alternate_red.svg" alt="https://app.notion.com/icons/help-alternate_red.svg" width="40px" />

What do we see? Are they concordant? Can you think of reasons they are/aren’t?

</aside>

---

# Day 2: Simulating SFS

For this part of the lab, we will use code from Eric Anderson’s tutorial of the 1D SFS: [https://eriqande.github.io/coalescent-hands-on/004-one-dimensional-SFS.nb.html](https://eriqande.github.io/coalescent-hands-on/004-one-dimensional-SFS.nb.html), as well as adapt it for our own purposes.

For starters, let’s learn how to plot the neutral SFS, based on expectations. You will recall that under the model that there are infinitely many alleles, and every site can only mutate once, if *i* is the number of haploid chromosomes in our sample, the expected number of mutations in the sample (i.e. a neutral expectation of the number of segregating sites) is q/*i*, where q = 4Nem

For instance, let’s simulate this for a sample of 50 (25 diploid) chromosomes (*i*), and we have discovered a total of 10k SNP’s. Let’s simulate this using ms, and see if what we obtain from ms “fits” the neutral expectation. So go back to your Unix command line, and use:

```bash
ms 50 10000 -s 1 > out.snps
```

Now let’s simulate the neutral SFS in R (expectation), and overlay the ms output on it.

```r
NumSNPs <- 100000
NumSam <- 50 # number of haploid chromosomes

# here are the unnormalized fractions we expect to find
fracts <- 1 / 1: (NumSam - 1)

# normalize so they sum to one, then multiply by NumSNPs
S <- NumSNPs * fracts / sum(fracts)
# plot S
barplot(S,xlab="i",ylab="E(S)",main="Neutral SFS")

#' parse ms output with one snp per tree simulated and return the SFS
#' Install some packages first – tibble, readr, dplyr
#' @param nsam The number of haploid chromosomes simulated
#' @param file The name of the file.  By default = "out.snps"

install.packages("dplyr")
install.packages("readr")
install.packages("tibble")
library(dplyr)
library(readr)
library(tibble)
ms2sfs <- function(nsam, file = "out.snps") {
  x <- readr::read_lines(file)
  mat <- matrix(x[x == "0" | x == "1"], nrow = nsam)
  
  tibble(
    S = as.numeric(colSums(mat == 1))
  ) %>%
    count(S) %>%
    left_join(tibble(i = 1:(nrow(mat) - 1)), ., by = c("i" = "S")) %>%
    rename(S = n) %>%
    mutate(S = ifelse(is.na(S), 0, S))
}
simS <- ms2sfs(50)
simS
barplot(S,xlab="i",ylab="E(S)",main="Neutral SFS")
barplot(t(as.matrix(simS)),add=TRUE,col=2)
```

![image.png](Physalia%20Course/image.png)

---

# Day 3: Evolutionary History & Demographic Analyses

Read more about Fastsimcoal28 here: [http://cmpg.unibe.ch/software/fastsimcoal2/](http://cmpg.unibe.ch/software/fastsimcoal2/)

### Setting up FSC28

1. download this zip folder: 
    
    ```bash
    cd ~/Documents/Tools
    wget https://cmpg.unibe.ch/software/fastsimcoal28/downloads/fsc28_linux64.zip
    ```
    
2. Unzip the folder and install
    
    ```bash
    unzip fsc28_linux64.zip
    cd fsc28_linux64/
    chmod +x fsc28
    ```
    
3. Add it to your path permanently
    
    ```bash
    pwd 
    echo 'export PATH="$HOME/Documents/Tools/fsc28_linux64:$PATH"' >> ~/.bashrc
    source ~/.bashrc
    cd
    fsc28
    ```
    

### Setting up the coalescent simulations

We will use the example files that you can find under `~/Documents/Tools/fsc28_linux64/example files/2PopDivMigr20Mb` for our lab today. If you cd into this folder:

```bash
cd ~/Documents/Tools/fsc28_linux64/example\ files/2PopDivMigr20Mb
```

you’ll notice three files: `.obs`, `.tpl`, and `.est`.

The `.obs` file contains the 2D SFS generated from 2 populations, 5 individuals each. It looks like this:

`2PopDivMigr20Mb_jointDAFpop1_0.obs`:

```
1 observations

d0_0    d0_1    d0_2    d0_3    d0_4    d0_5

d1_0    19985547        8211    1415    316     55      10

d1_1    1266    101     37      16      5       1

d1_2    611     42      20      8       2       0

d1_3    486     31      12      5       0       0

d1_4    479     15      9       2       3       1

d1_5    1189    46      22      19      18      0
```

The `.tpl` and `.est` files contains all the simulation parameters – we will spend some time going over these.

For the rest of the lab, we will adapt material from my buddy Vitor Sousa’s tutorial: [https://speciationgenomics.github.io/fastsimcoal2/](https://speciationgenomics.github.io/fastsimcoal2/)

### Running FSC

Let’s go ahead and run fsc28 on these parameters. To do so, use this command:

```
fsc28 -t 2PopDivMigr20Mb.tpl -e 2PopDivMigr20Mb.est -d -0 -C 10 -n 10000 -L 40 -s 0 -M
```

This should run 10000 iterations of fsc27, using the 2D SFS, under the specified simulation parameters, removing all monomorphic sites (-M), and SFS sites with less than 10 entries (just saves time), 40 optimization cycles, and telling it to output all the SNPs (-s).

Now let’s take a look at the output files produced and interpret them.

### Finding Best Parameter Estimates

Note that we have only performed one run so far; ideally, we want to perform this a few times (>=100) to be able to obtain the “best” estimates. So let’s go ahead and run this a few times (say 5) in the interest of time. This should take about 3-5 minutes to run.

```bash
cd ~/Documents/Tools/fsc28_linux64/example\ files/2PopDivMigr20Mb
for i in {1..5}
do
	mkdir run$i
	cp 2PopDivMigr20Mb_jointDAFpop1_0.obs run$i/
	cp 2PopDivMigr20Mb.tpl run$i/
	cp 2PopDivMigr20Mb.est run$i/
	cd run$i
	fsc28 -t 2PopDivMigr20Mb.tpl -e 2PopDivMigr20Mb.est -d -0 -C 10 -n 10000 -L 40 -s 0 -M
	cd ..
done
```

The “best” run is going to the be run with the smallest difference between the maximum estimated likelihood and the maximum observed likelihood. To find this, let’s use a Unix shell script that calculates the delta lhood for each run, and sorts it by smallest absolute difference to greatest:

```bash
awk '
FNR==1 {
  for (i=1; i<=NF; i++) {
    if ($i=="MaxEstLhood") est=i
    if ($i=="MaxObsLhood") obs=i
  }
  next
}
{
  delta = $est - $obs
  absdelta = (delta < 0 ? -delta : delta)

  # extract run number from path (run1, run2, etc.)
  match(FILENAME, /run[0-9]+/)
  run = substr(FILENAME, RSTART+3, RLENGTH-3)

  print run, absdelta
}
' run{1..5}/2PopDivMigr20Mb/2PopDivMigr20Mb.bestlhoods \
| sort -k2,2n
```

You should see something like this: 

```
4 2.239
1 2.282
2 2.317
3 2.454
5 9.527
```

In this case, the top run obtained is run 4. Yours may be different. We can now just use these estimates as the “best”. However, note that these are point estimates, and ideally, we want to obtain confidence intervals around these. One way to do this is to use parametric bootstrapping – the idea is to take the new SFS obtained from the best simulated run as input, and simulate a 100 or so runs from that. Then repeat the estimation procedure we just did across these 100 bootstrap runs. This will get us variance around the best estimates.

Also, ideally, we want to test a variety of models – see Vitor’s notes for details of this – we will work on this after we’re done with Part 3, and if we have time. Else please make sure to try this on your own time.

However, we will just go with these best estimates and see if our real (expected SFS) “fits” the simulated data (observed SFS).

### Goodness of Fit of Observed and Expected SFS

We will use the `SFStools.R` script ([https://github.com/marqueda/SFS-scripts/](https://github.com/marqueda/SFS-scripts/)) for this purpose. Go to the Git page, and just download the `SFStools.R` script (or copy the contents and paste into a file on jetstream called `SFStools.R`. Alternately, I’ve also uploaded this to your Canvas page.

Now open `R`, and install the package called `optparse`, which is required by SFStools.R:

```r
install.packages("optparse")
```

**** say `yes` when prompted**

Thereon, quit R and cd into the output folder for your best run (should contain a file named `2PopDivMigr20Mb_jointDAFpop1_0.txt`). If your best run was run 4, then do the following:

```bash
cd ~/Documents/Tools/fsc28_linux64/example\ files/2PopDivMigr20Mb/run4/2PopDivMigr20Mb
```

Copy the `2PopDivMigr20Mb_jointDAFpop1_0.obs` file into this folder. 

```bash
cp ../2PopDivMigr20Mb_jointDAFpop1_0.obs .
```

Also, make sure that your `SFStools.R` script is in this folder! 

Now run SFStools.R to plot the goodness of fit:

```bash
Rscript SFStools.R -t print2D -i 2PopDivMigr20Mb
```

This should output a `2PopDivMigr20Mb_2DDAFs.pdf` into your folder. Open this file and take a look at it. 

![Screenshot 2026-03-25 at 10.20.16 AM.png](Physalia%20Course/Screenshot_2026-03-25_at_10.20.16_AM.png)

<aside>
<img src="https://app.notion.com/icons/help-alternate_red.svg" alt="https://app.notion.com/icons/help-alternate_red.svg" width="40px" />

Do they look the same? If not, why do you think so?

</aside>

### Testing Different Models

Let’s now edit the `.tpl` and `.est` files to test a variety of models. There are several examples provided in Vitor’s tutorial. Let’s go over these, and you can pick and choose a model you want to run.

Thereon, repeat the process above (Parts 2 and 3) for your model of choice. We can the use the difference between the observed and expected log likelihood values to obtain the “best” model.

## CoalMiner

You’ve now learned how to  estimate evolutionary history from many data types, like the site frequency spectrum (SFS). SFS-based methods, like [fastsimcoal](https://cmpg.unibe.ch/software/fastsimcoal28/), use the SFS to infer evolutionary history by simulating “expected” SFS’s under user-defined demographic topologies and comparing the simulated SFS to the observed SFS.

You can also use [CoalMiner](https://github.com/raywray/CoalMiner), a fastsimcoal wrapper that Raya built as part of her dissertation research. Previously, users had to “hand-draw” out every topology they wanted to test (like you did above), thereby limiting the number of possible histories to test. CoalMiner overcomes this limitation by generating thousands of random, possible topologies to explore many different histories with fastsimcoal. 

### Setting up CoalMiner

In order to run CoalMiner, we have to first set up mamba

#### Mamba

**What is mamba?** Conda is the standard package and environment manager. Mamba is a faster reimplementation that works with the same commands. You can use either, but mamba is usually quicker at solving dependencies and installing software.

**Mamba Installation**

Download the installer

```bash
cd 
wget -O Miniforge3.sh "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
```

Run the installer

```bash
bash Miniforge3.sh
```

It will ask you where to install. The default is usually `~/miniforge3`

Activate conda

```bash
source ~/miniforge3/etc/profile.d/conda.sh
```

Initialize your shell (so that you don’t have to run that source command every time)

```bash
mamba shell init
```

Then close and reopen the terminal

**Check if mamba is available**

By default, Miniforge comes with `conda`. To install `mamba` in the base environment:

```bash
conda install mamba -n base -c conda-forge -y
```

Close and reopen the terminal

**Test the mamba installation**

```bash
mamba --version
```

### Installing CoalMiner

Now that we have mamba installed, we can install CoalMiner!

1. Download CoalMiner in the `~/Tools` folder
    
    ```bash
    cd ~/Documents/Tools
    git clone https://github.com/raywray/CoalMiner.git
    ```
    
2. Move into the CoalMiner directory
    
    ```bash
    cd CoalMiner
    ```
    
3. Install all necessary conda/mamba packages and create a conda environment (will need to have [anaconda](https://docs.anaconda.com/anaconda/install/) or [miniconda](https://docs.anaconda.com/free/miniconda/miniconda-install/) installed prior) with the following command:
    
    ```bash
    mamba env create -f environment.yml -y
    ```
    
4. Activate the environment
    
    ```bash
    mamba activate coalminer_env
    ```
    

### **How to Use CoalMiner (FYI)**

**Input Files**

*CoalMiner* requires only 2 types of input files: an SFS and a `.yml` with user parameters.

**SFS**

Users can create their SFS's from `.vcf` files using several packages, including using the [PPP](https://ppp.readthedocs.io/en/latest/PPP_pages/Input_File_Generators/vcf_to_fastsimcoal.html) or [easySFS](https://github.com/isaacovercast/easySFS) packages.

You can specify the paths to your `.obs` files directly in the user parameter `.yml` file (see below), or alternatively place them directly in the *CoalMiner* directory using:

```bash
cp [prefix]_joint*.obs CoalMiner/
# Where [prefix] is your chosen internal prefix for your files
```

**User parameter `.yml`**

This file must contain the following information

- `INPUT_PREFIX`: the output prefix the user would like to use
- `NUM_POPS`: the number of populations being tested
- `SAMPLE_SIZES`: as a bulleted list, the number of sampled individuals from each population

Additionally, prior distributions, ranges and types must be provided for (under the `MODEL_PARAMS` section):

- mutation rates: `mutation_rate_dist`
- effective population sizes: `effective_pop_size_dist`
- migration rates: `migration_dist`
- time in generations: `time_dist`
- and an optional value for the maximum number of generations between events (default=1000): `max_time_between_events`

Optional Parameters:

- `OUTPUT_DIR`: path for output
- `NUM_RANDOM_MODELS`: the number of random topologies to generate (defaulted to 100)
- `OBS_FILES`: list of paths to your `.obs` files. If not provided, *CoalMiner* will look for files matching `INPUT_PREFIX*.obs` in the current directory. Supports absolute paths, relative paths, and `~` for home directory. Example:

```yaml
OBS_FILES:
  - /absolute/path/to/hom_sap_DSFS.obs
  - relative/path/to/hom_sap_jointDAFpop1_0.obs
  - ~/data/hom_sap_jointDAFpop2_0.obs
```

Example input `.yml` files can be found in the `example_input_files/` directory.

#### Running *CoalMiner*

After the input have been created, running *CoalMiner* is very simple and can be done with the following command: `python3 [path_to_coalminer.py] [path_to_user_input_yml]`

For example:

```bash
python3 /Users/foo/Projects/CoalMiner/coalminer.py /Users/foo/Projects/coalminer_input.yml
```

#### Output Files

CoalMiner generates random `.est` and `.tpl` files and saves them in directories titled `{prefix}_random_model_1`, `{prefix}_random_model_2`, etc., in the output directory. It also copies the provided SFS files into the respective model directories. Example output files can be seen in the `tutorial/example_output_files` directory.

### Part 1: Setting up topologies

1. Create a new folder for our lab today (if you haven’t already)
    
    ```bash
    mkdir ~/Documents/Lab4
    ```
    
2. We will use the example files that that we used earlier in the lab: `2PopDivMigr20Mb.tpl`, `2PopDivMigr20Mb.est`, `2PopDivMigr20Mb_jointDAFpop1_0.obs`. Let’s copy those into our Lab4 folder:
    
    ```bash
    cp ../Tools/fsc28_linux64/example\ files/2PopDivMigr20Mb/2PopDivMigr20Mb.tpl .
    cp ../Tools/fsc28_linux64/example\ files/2PopDivMigr20Mb/2PopDivMigr20Mb.est .
    cp ../Tools/fsc28_linux64/example\ files/2PopDivMigr20Mb/2PopDivMigr20Mb*.obs .
    ```
    

The `.obs` file contains the 2D SFS generated from 2 populations, 5 individuals each. It looks like this:

```
1 observations
	d0_0	d0_1	d0_2	d0_3	d0_4	d0_5
d1_0	19985547	8211	1415	316	55	10
d1_1	1266	101	37	16	5	1
d1_2	611	42	20	8	2	0
d1_3	486	31	12	5	0	0
d1_4	479	15	9	2	3	1
d1_5	1189	46	22	19	18	0
```

The `.tpl` and `.est` files contains all the simulation parameters – we will spend some time going over these.

The `.tpl` file is what creates the skeleton for the history. You’ll notice that instead of explicit numbers for rates, years, other parameters, it uses variables like `migr21`. Here is what the `.tpl` looks like: 

```
//Parameters for the coalescence simulation program : fsimcoal2.exe
2 samples to simulate :
//Population effective sizes (number of genes)
NPOP1
NPOP2
//Samples sizes and samples age 
5
5
//Growth rates	: negative growth implies population expansion
0
0
//Number of migration matrices : 0 implies no migration between demes
2
//Migration matrix 0
0 migr21
migr12 0
//Migration matrix 1: No migration
0 0
0 0
//historical event: time, source, sink, migrants, new deme size, new growth rate, migration matrix index
1   historical event
TDIV 1 0 1 RESIZE0 0 1
//Number of independent loci [chromosome] 
1 0
//Per chromosome: Number of contiguous linkage Block: a block is a set of contiguous loci
1
//per Block:data type, number of loci, per generation recombination and mutation rates and optional parameters
FREQ  1   0   2.5e-8 OUTEXP
```

The `.est` file contains the values for the variables found in the `.tpl`. It offers a range of values for those variables which fsc28 will pull from during its simulations. This is what the `.est` file looks like:

```
// Search ranges and rules file
// ****************************

[PARAMETERS]
//#isInt? #name   #dist.#min  #max 
//all Ns are in number of haploid individuals
1  NPOP1       logunif  10   1e7   output
1  NPOP2       logunif  10   1e7   output
1  NANC        logunif  10   1e7   output
1  TDIV        logunif  10   1e5   output 
0  migr12      logunif  1e-10 1e-1   output 
0  migr21      logunif  1e-10 1e-1   output 

[RULES]

[COMPLEX PARAMETERS]

0  RESIZE0   = NANC/NPOP1      hide

```

#### Running FSC

Let’s go ahead and run fsc28 on these parameters. To do so, use this command (in your `~/Lab4` directory):

```bash
fsc28 -t 2PopDivMigr20Mb.tpl -e 2PopDivMigr20Mb.est -d -0 -C 10 -n 10000 -L 40 -s 0 -M
```

This should run 10000 iterations of fsc28, using the 2D SFS, under the specified simulation parameters, removing all monomorphic sites (`-M`), and SFS sites with less than 10 entries (just saves time), 40 optimization cycles, and telling it to output all the SNPs (`-s`).

If you know exactly which evolutionary history you want to test, running fastsimcoal is as simple as the above. However, if you want to explore several possible histories, more than you can think of yourself, you can use CoalMiner to relieve the burden of making your own `.tpl` and `.est` files

### Part 2: CoalMiner

#### Setup

To run CoalMiner, we just need the `.obs` SFS files and the `.est` parameter ranges. CoalMiner will use those and create as many random topologies as you want. Typically, it’s good practice to do at least 100, but for the purposes of our lab we will only do 10. 

1. Make a new file called `2PopDivMigr20Mb.yaml`
2. Copy and paste the following into that file:
    
    ```
    INPUT_PREFIX: 2PopDivMigr20Mb
    OUTPUT_DIR: 2PopDivMigr20Mb_coalminer_models
    NUM_RANDOM_MODELS: 10
    NUM_POPS: 2
    SAMPLE_SIZES:
      - 5
      - 5
    OBS_FILES:
      - 2PopDivMigr20Mb_jointDAFpop1_0.obs
    MODEL_PARAMS:
      mutation_rate_dist:
        min: 2.5e-8
        max: 2.5e-8
        type: unif
      effective_pop_size_dist:
        min: 10
        max: 1e7
        type: logunif
      migration_dist:
        min: 1e-10
        max: 1e-1
        type: logunif
      time_dist:
        min: 10
        max: 1e5
        type: logunif
      max_time_between_events: 10000
    
    ```
    
    We pulled these numbers from the `.est` file that we already have. We need to give these to CoalMiner so that it can add these to its `.est` files that it will generate.
    

#### Running CoalMiner

We are now ready to run CoalMiner! Copy and paste the following into a script called `run_coalminer.sh`

```bash
coalminer_ex="$HOME/Documents/Tools/CoalMiner/coalminer.py"
config_yaml="2PopDivMigr20Mb.yaml"

python3 $coalminer_ex $config_yaml
```

In your `Lab4` directory you should now see a folder called `2PopDivMigr20Mb_coalminer_models` which should have sub folders called `random_model_1`, `random_model_2`, etc. Those are the random topologies generated with CoalMiner that we can use as input for fastsimcoal28.

## Part 3: Running Fastsimcoal With CoalMiner Models

### Estimate with FSC

This part will look similar to what we did earlier in the lab, but instead of just testing one evolutionary model, we’re going to test all 10 we created with CoalMiner.

In our previous fastsimcoal run, we only performed one run; ideally, we want to perform this a few times (>=100) per model to be able to obtain the “best” estimates per model. So let’s go ahead and run this a few times (say 5) in the interest of time. This should take about 15-20 minutes to run. We will copy and paste the following into a new script called `run_fsc.sh`

```bash
#!/bin/bash

# Script to run fsc28 iterations across coalminer model subdirectories

# Base directory containing the model subdirectories
BASE_DIR="2PopDivMigr20Mb_coalminer_models"

# Loop through each random_model_* subdirectory
for model_dir in "$BASE_DIR"/random_model_*; do
    if [ -d "$model_dir" ]; then
        echo "Processing $model_dir..."
        
        # Loop to create 5 run subdirectories
        for i in {1..5}; do
            run_dir="$model_dir/run_$i"
            
            # Create the run directory
            mkdir -p "$run_dir"
            
            # Copy .obs, .tpl, and .est files into the run directory
            cp "$model_dir"/*.obs "$run_dir/" 2>/dev/null
            cp "$model_dir"/*.tpl "$run_dir/" 2>/dev/null
            cp "$model_dir"/*.est "$run_dir/" 2>/dev/null
            
            # Run fsc28 in background
            (
                cd "$run_dir" || exit
                echo "  Running fsc28 in $run_dir..."
                fsc28 -t 2PopDivMigr20Mb.tpl -e 2PopDivMigr20Mb.est -d -0 -C 10 -n 1000 -L 40 -s 0 -M
            ) &
        done
        
        # Wait for all background jobs from this model to complete
        wait
        echo "Completed processing $model_dir"
        echo ""
    fi
done

echo "All iterations complete!"
```

### Find the best runs of each model

We now have 5 models that have each been run 5 times. We need to extract the best run (i.e. the run with the highest likelihood) out of each model. Remember, we will do that by calculating the difference between the maximum possible likelihood (`MaxObsLhood`) and the obtained likelihood (`MaxEstLhood`) in the `.bestlhoods` files.

First, look at the `.bestlhoods` file for one of the runs. Here’s an example: 

```
MUTRATE$	N_POP0$	N_POP1$	N_POPG$	MIG1G$	MIGG0$	MIG10$	MIG01$	MIGG1$	MIG0G$	T_DIVG0$	RELANC01$	T_DIV01$	MaxEstLhood	MaxObsLhood
2.50000e-08	1352	55	352505	0.0018312	0.0477520	2.90639e-04	1.18238e-08	2.36203e-04	2.30244e-07	151	0.1735664	319	-10095.236	-10093.211
```

We will write a script that goes through each `.bestlhoods` file for each run for each model, calculates that difference, and then copies the best run into a new dir called `best_run/` for each model. Create a new file called `find_best.sh` and copy and paste the following into it:

```bash
#!/bin/bash

# Script to find the best run for each random model based on likelihood differences
# For each model, calculates MaxObsLhood - MaxEstLhood and identifies the run with smallest difference

# Find all coalminer_models directories
for coalminer_dir in 2PopDivMigr20Mb_coalminer_models; do
    if [[ ! -d "$coalminer_dir" ]]; then
        continue
    fi
    
    echo "Processing $coalminer_dir..."
    
    # Iterate through each random_model subdirectory
    for model_dir in "$coalminer_dir"/random_model_*; do
        if [[ ! -d "$model_dir" ]]; then
            continue
        fi
        
        model_name=$(basename "$model_dir")
        echo "  Analyzing $model_name..."
        
        # Output file for likelihood differences
        output_file="$model_dir/likelihood_differences.txt"
        echo "run\tlikelihood_difference" > "$output_file"
        
        best_run=""
        best_diff=""
        
        # Iterate through each run directory
        for run_dir in "$model_dir"/run_*; do
            if [[ ! -d "$run_dir" ]]; then
                continue
            fi
            
            run_name=$(basename "$run_dir")
            
            # Find the bestlhoods file (there should be one per run)
            bestlhoods_file=$(find "$run_dir" -name "*.bestlhoods" -type f | head -1)
            
            if [[ -f "$bestlhoods_file" ]]; then
                # Extract MaxEstLhood and MaxObsLhood from the second line
                # They are the last two columns
                values=$(tail -1 "$bestlhoods_file" | awk '{print $(NF-1), $NF}')
                max_est=$(echo "$values" | awk '{print $1}')
                max_obs=$(echo "$values" | awk '{print $2}')
                
                # Calculate the difference: MaxObsLhood - MaxEstLhood
                diff=$(echo "$max_obs - $max_est" | bc -l)
                
                # Write to output file
                echo -e "$run_name\t$diff" >> "$output_file"
                
                # Track the best (smallest difference) run
                if [[ -z "$best_diff" ]] || (( $(echo "$diff < $best_diff" | bc -l) )); then
                    best_diff=$diff
                    best_run=$run_dir
                fi
                
                echo "    $run_name: difference = $diff"
            else
                echo "    WARNING: No bestlhoods file found in $run_dir"
            fi
        done
        
        # Copy the best run directory as "best_run"
        if [[ -n "$best_run" ]]; then
            best_run_dest="$model_dir/best_run"
            
            # Remove existing best_run if it exists
            if [[ -d "$best_run_dest" ]]; then
                rm -rf "$best_run_dest"
            fi
            
            cp -r "$best_run" "$best_run_dest"
            echo "  ✓ Best run: $(basename $best_run) (difference: $best_diff)"
            echo "  ✓ Copied to: $best_run_dest"
        else
            echo "  WARNING: No valid runs found for $model_name"
        fi
        
        echo ""
    done
done

echo "Done! All models processed."
```

Run that with: `bash find_best.sh`

Voila! You now know how to run FSC28 with automatic topology generators like CoalMiner!

---

# Day 4: Demographic Inference with PSMC & IMa3

## PSMC & MS

For today’s lab, we will learn one of the most useful population genetics tools out there – a coalescent simulator called ms (Hudson 2002). Various versions of this tool have since been developed, including msHOT, msvar, msprime, tskit, etc., which are all just as great and including a variety of functions. But we’re going to stick to some basics and learn how to do simulations with ms first. We will learn msprime + tskit later on in the semester to simulate selection and other complex demographic scenarios. After we learn how to simulate data using ms, we will then utilize a tool called PSMC (Li and Durbin 2011) to estimate historical Ne. Recall that the coalescence rate is proportional to t/2Ne, where t is the time (backwards) and Ne is the effective population size. PSMC utilizes this equation to estimate Ne backwards time.

Hudson, R. R. (2002) Generating samples under a Wright-Fisher neutral model of genetic variation. Bioinformatics 18: 337-338.

Li, H. and Durbin, R., 2011. Inference of human population history from individual whole-genome sequences. *Nature*, *475*(7357), pp.493-496.

### Downloading and compiling softwares

#### **Download and compile ms**

- Go to [http://home.uchicago.edu/rhudson1/source/mksamples.html](http://home.uchicago.edu/rhudson1/source/mksamples.html) and download the file ms.tar.gz
- Uncompress the file

```bash
tar -zxvf ./ms.tar
```

- Compile ms

```bash
cd msdir
gcc -O3 -o ms ms.c streec.c rand1.c -lm
./ms
```

Have a look to the ms *readme* file for more details. The original paper can be viewed [here](http://bioinformatics.oxfordjournals.org/content/18/2/337.short). 

This should show the ms command options; now we can set PATH:

```bash
pwd
```

Copy the path that shows up, then:

```bash
export PATH=$PATH:/path/you/copied/
```

**PLEASE REPLACE WITH THE PATH YOU COPIED**. Now you should be set.

#### **Download and compile psmc**

- Clone the github repository

```bash
  git clone https://github.com/lh3/psmc.git
```

- Compile

```bash
cd psmc
make
cd utils
make
```

The model of the PSMC was published by Li and Durbin in 2011. 

### Simulating using ms

The basic command line for ms is:

```bash
ms nsam nreps -t q
```

Where:

- q = 4N0m
- nsam = # of individuals
- nreps = # of loci
- m = neutral mutation rate per locus

Try: 

```bash
ms 4 2 -t 5.0
```

**What does this output? How can we interpret this?**

We can also output gene trees instead and simulate sequence data from that (refer to the manual).

Fixing # of segregating sites:

```bash
ms nsam nreps -s segsites
```

Population size change:

```bash
ms nsam nreps -t q -G a
```

where $\alpha$ is the exponential growth rate.

We can also generate sequence data from ms simulated trees. You will need another tool called seq-gen to do this. So download that (remember to do all this in tools):

```bash
wget [https://github.com/rambaut/Seq-Gen/archive/refs/tags/1.3.4.zip](https://github.com/rambaut/Seq-Gen/archive/refs/tags/1.3.4.zip)
unzip 1.3.4.zip
cd Seq-Gen-1.3.4/source
make
pwd
export PATH=$PATH:/home/exouser/…
```

This will install seq-gen in this folder; make sure to set the PATH to this.

Then go back to where you were simulating samples, and simulate a tree sequence using:

```bash
ms 10 1 -t 1000 -T | tail +4 | grep -v // > treefile
/home/exouser/Lab3/Seq-1.3.4/source/seq-gen -mHKY -l 100 treefile -of > example.fasta
```

You can now also read these FASTA files into R using the pegas package (we’ve installed this before); so go into R, load the library:

```r
library(pegas)
x<-read.dna("example.fasta","fasta")
theta.s(x)
#This will estimate Watterson’s Theta from this file
seg.sites(x) #shows all the segregating sites in the data
length(seg.sites(x)) #returns number of segregating sites
```

**What do you notice about this estimate of theta? Why is it different from the $\Theta$ = 1000 we set while simulating the data?**

We can also use the sample_stats program that comes bundled with ms to do some more summary statistics (without simulating sequences). I’ll walk you through this (see pages 20-21 of the ms manual).

### Simulating with PSMC

For the analysis we will generate a dataset similar to the first dataset used in the Supplementary Materials of the [Li and Durbin paper](http://www.nature.com/articles/nature10231).

#### **Download the python scripts**

```bash
  git clone https://github.com/willyrv/ms-PSMC.git
```

Finaly, create a new folder and copy the binary files `*./msdir/ms*` and `*./psmc/psmc*` as long as the python scripts.

#### **Simulating data and running the analysis**

I will suppose you have all this file in a folder:

```
|- ms
|- psmc
|- ms2psmcfa.py
|- plot_results.py
```

You need to verify that the files have execution permissions. To give execution permissions to the files type:

```bash
  chmod +x ./*
```

**1-) Simulate the data with *ms*. Run:**

```bash
./ms 2 100 -t 30000 -r 6000 30000000 -eN 0.01 0.1 -eN 0.06 1 -eN  0.2 0.5 -eN 1 1 -eN 2 2 -p 8  > sim1.ms
```

Normally this takes less than 30 seconds and should produce one output file (here called “sim1.ms”). Now we will use the *ms2psmcfa.py* python script to convert this ms output into the input file of PSMC.

**2-) Run:**

```bash
  ./ms2psmcfa.py ./sim1.ms > sim1.psmcfa
```

This creates the file “sim1.psmcfa” which is the input of PSMC. (This step is also fast, less than 30 seconds). Now we can run the PSMC analysis. For explanations about the parameters, see the [README](https://github.com/lh3/psmc/blob/master/README) file of PSMC.

**3-) Run:**

```bash
  ./psmc -N25 -t15 -r5 -p 4+25*2+4+6 -o dem_history_sim1.psmc ./sim1.psmcfa
```

This is a bit long (about 3 hours). At the end, you should get a file like [this](http://wrodrigu.perso.math.cnrs.fr/GTPB/tutorial_psmc/result_files/dem_history_sim1.psmc)

If you don’t want to wait, you can download the result file

```bash
wget http://wrodrigu.perso.math.cnrs.fr/GTPB/tutorial_psmc/result_files/dem_history_sim1.psmc
```

Once the psmc analysis is finished, you can plot the results.

**4-) Run:**

```bash
  ./plot_results.py
```

And you will finally get a figure with the inferred demographic history (dashed blue line) and the real history (continuous black line) corresponding to the `*ms*`command.

![results](https://gtpb.github.io/PGDH19/assets/ms-PSMC_results.png)

You can also plot the psmc results by using the perl script `*utils/psmc_plot.pl*` which comes with the PSMC software.

## **Isolation with Migration Analyses**

### Background

The Isolation with Migration (IM) class of models (Nielsen and Wakeley 2001) have been utilized extensively since their inception as a framework for inferring evolutionary history of species and populations.

The IM model is ideal for scenarios where you sample and genotype/sequence individuals from:

- two or more species that are hypothesized to be speciating allopatrically, with continued gene flow
- two or more populations that are structured/admixed
- hybrid species
- species with secondary contact
- species/populations with hybridization/admixture with unsampled ghost populations

Alternately, if you’re a data-up person, IMa3 (and MigSelect, IMa2p) are ideal for analyses of multi-locus genetic/genomic/haplotypic data generated using (a) whole genomic sequencing, (b) Sanger sequencing of individual loci, both nuclear and organellar, (c) RADseq (and variants of it), (d) microsatellite genotyping, to name a few.

Importantly, IMa3 (and the IM class of programs) generate evolutionary history, estimated as effective population sizes (or scaled as population mutation rates), divergence times, and migration rates by sampling genealogies (for more details on the broader class of genealogy samplers, see Kuhner 2009). Other genealogy samplers include LAMARC (Kuhner 2006), MIGRATE-n (Beerli and Felsenstein 2001), MIST (Chung and Hey 2017), MDIV (Nielsen and Wakeley 2001), IM (Hey and Nielsen 2004), IMa2 (Hey and Nielsen 2007, Hey 2009). They all broadly utilize a Bayesian (Metropolis-Coupled) Markov Chain Monte Carlo (MCMCMC) algorithm to sample genealogies guided by an evolutionary tree to estimate/approximate the posterior density distribution of evolutionary parameters. They all harken back to the model of Felsenstein 1981:

![image.png](Physalia%20Course/image%201.png)

Consider an alternative expression, that also integrates over *G* , but that directly yields a posterior probability of Θ

![image.png](Physalia%20Course/image%202.png)

This is an expectation of *P*(Θ |*G*) and can be approximated given a sample of **genealogies drawn at random from the posterior distribution of *G, P*(*G* | *X*)

![image.png](Physalia%20Course/image%203.png)

![image.png](Physalia%20Course/image%204.png)

This step does not depend on the data, *X*.  All the information in the date is contained in the sample drawn from *P*(*G*|*X*)

Yields an analytic function, different from Nielsen & Wakeley (2001) approach which estimates the probability from the residence times in the MCMC

Using MCMC to generate samples of genealogies drawn from *P*(*G*|*X*)

![image.png](Physalia%20Course/image%205.png)

- It is not difficult to calculate *P*(*X*|*G*).
- But how to calculate the prior probability of *G, P*(*G*) ?
- In fact this can be calculated analytically for the main demographic components of Θ, assuming a uniform prior for Θ

![image.png](Physalia%20Course/image%206.png)

In short, the sequence of operations performed are:

- Run a Markov chain over *G* and generate random samples from *P*(*G* | *X*)
- For each *G* drawn from this distribution, save *P*(*G*) and all necessary information for calculating *P*(*G*|Θ).
- Build a function that approximates the posterior density of Θ

![image.png](Physalia%20Course/image%207.png)

- This is an analytic function, and can be evaluated for any value of Θ
- The function can be differentiated and searched for maxima.

However, these computations and sampling along Metropolis Coupled Markov Chains can be potentially slow and difficult to reach “convergence” or “stationarity”, especially with a large number of (a) loci, (b) individuals, (c) sampled populations. An excellent and straightforward strategy to leverage the power of parallel processing and modern-day high performance computing (HPC) facilities is to distribute these Metropolis Coupled Markov Chains among multiple processors, or “threads”. The most important part of this strategy is to ensure that the sampling process is synchronized across chains. IMa3’s parallel algorithm strategically handles these scenarios of computational difficulties with parallelization, details of which are described in Sethuraman and Hey 2015.

![image.png](Physalia%20Course/image%208.png)

![image.png](Physalia%20Course/image%209.png)

What’s cool about IMa3? Fast, faster, faster…

![image.png](Physalia%20Course/image%2010.png)

My goals in this workshop are manifold:

- help you understand the fundamental algorithm, and parameters estimated by IMa3
- describe installation, and computational considerations while working with IMa3
- describe all command line options in IMa3, and their individual utilities, by working through some previously simulated examples
- understand the output files produced by IMa3, and how to interpret them, as well as build your own plots of density distributions in R
- work through a real life “work-flow”, starting with whole-genomic data, downloaded as a VCF file from The Great Ape Genome Project to estimate the evolutionary history of two species – *Pan troglodytes* *troglodytes*, and *Pan troglodytes verus*.
- provide suggestions for how you should set up IMa3 runs with your own data
- briefly introduce IMGui (Knoblauch et al. 2017), and IMfig programs
- and if we have more time, work through an example of simulating your own genomic data with *ms* (Hudson 2002) under an IM model, and running IMa3 analyses on these simulated data.

### **Installation:**

IMa3 was written using C++ and OpenMPI, and so it is imperative that you install OpenMPI on your machines first. OpenMPI installation and source code can be downloaded from [https://www.open-mpi.org/](https://www.open-mpi.org/)

(**Note:** however, that if you’re NOT a root user, and don’t have administrator privileges on your machine that you’re planning on using, you might have to install OpenMPI locally using with `prefix=/path/to/local/installation`, then change your shell profile file or local `PATH` to include the path to OpenMPI libraries and executables).

Now follow installation instructions on the GitHub page:

[https://github.com/jodyhey/IMa3](https://github.com/jodyhey/IMa3)

This will allow you to install IMa3 locally, with C++/OpenMPI bindings. Note however that if you’re using the autoconf way of installation, your computer does need to have autoconf installed. The easiest way of installation however is to install the program from source, detailed instructions for which are provided.

### **IMa3 command line:**

For a detailed list of command line options, refer to Jody’s manual on IMa2, which can be accessed here (we will use this manual to go over all the individual command line options): [https://bio.cst.temple.edu/~hey/pdf/Using_IMa2_8_24_2011.pdf](https://bio.cst.temple.edu/~hey/pdf/Using_IMa2_8_24_2011.pdf)

[https://github.com/jodyhey/IMa3/blob/master/documentation/Using_IMa3.pdf](https://github.com/jodyhey/IMa3/blob/master/documentation/Using_IMa3.pdf)

Briefly, IMa3 is a program that is build to run on a Mac/Linux type environment, using the command line interface (CLI). We have also recently released a graphical user interface (GUI) for IMa3 analyses, as a suite of tools called IMGui, which can be downloaded here: [https://github.com/jaredgk/IMgui-electron-packages](https://github.com/jaredgk/IMgui-electron-packages)

#### **Example runs:**

IMa3 comes bundled with some example input files (inside the testbed folder downloaded alongside the Git repository). We will first play with some of these simulated data files.

To make sure that you download these:

```bash
git clone https://github.com/jodyhey/IMa3.git
cd IMa3/testbed/

```

Examples to try (M mode, with priors = posterior):

```bash
IMa3 –i ima3test3pop2loci.u –o ima3test3pop4loci.out -q1 -m0.1 -t1 -b100000 -L5000 -d200 -r25 -c0 -p4

mpirun -np 2 IMa3 –i ima3test3pop2loci.u –o ima3test3pop4loci.out -q1 -m0.1 -t1 -b100000 -L5000 -d200 -r25 -c0 -p4 -hn8 -ha0.95 -hb0.9
```

**Example workflow:**

Studies of genomic diversity and speciation in the great apes (humans, bonobos, chimpanzees, gorillas, and orangutans) have revealed several interesting aspects of their dynamics in Africa. Of particular interest are species divergences and gene flow between chimpanzees (Central – *Pan troglodytes troglodytes*, Western – *P.t.verus*, Eastern - *P.t.schweinfurthii*, and bonobos - *Pan paniscus*). Geographical ranges of bonobos and Central and Eastern chimpanzees are separated by the Congo and Ubangi rivers in Central Africa. While largely, there has been little/no evidence of gene flow between bonobos and chimpanzees, Hey 2010 also reported gene flow between the common ancestor of all chimpanzees and bonobos. Won and Hey 2005 also apply pairwise IM model estimates of divergence and migration and detect support for unidirectional gene flow from Bonobos to Central chimpanzees, estimated across 50 loci.

Today, we will investigate the divergence of bonobos from the Central chimpanzees, using genome-scale data. Variant calls to be used in this exercise were obtained from the Great Ape Genome Project dataset (Prado-Martinez et al. 2013), and filtered to remove missing genotypes, and non-biallelic SNP's.

Thereon, genome-wide differentiation Fst was calculated across 13 bonobos, 4 Central Chimpanzees in non-overlapping 10 kb windows, with a step size of 2 kb.

Sex chromosomes were filtered, and 200 autosomal loci were uniformly sampled after binning Fst values into 10 classes, with 20 loci sampled per bin for each set of comparisons. Variants were then further filtered using the HG38 assembly of the human genome to remove invariant sites, and sites that did not pass the quality filters imposed by the authors. Loci were then phased, and pruned for non-recombinant regions using a four-gamete test. Per site mutation rate of 2.3e-8 mutations per site per generation will be used (neutral mutation rate for humans and chimpanzees).

```bash
cp /home/user*/Share/verustrog200_IMa3.u .
```

1) You’ve been provided with an IMa3 formatted input file “verustrog200_IMa3.u” – let’s first look at this file, and understand how this was constructed.

2) Let’s think of a good set of command line parameters that we want to run this data file with. This would include decisions about:

(a) Burn-in iterations (-b)

(b) Number of genealogies to sample (-l)

(c) Number of processors to use (np)

(d) Heating scheme (-ha, -hb)

(e) Number of chains per processor (-hn)

(f) Maximum uniform prior values for all parameters (-q, -t, -m)

(g) Number of runs, and correspondingly, the seed to use (-s)

(h) Run parameters (-r)

(i) Printing parameters (-p)

3) Now let’s take a look at the prior file provided `priors_verustrog_IMa3.txt`, and understand how these were generated.

4) Now let’s set up some sample runs, examples of scripts for setting up runs on your HPC are provided. Note that these scripts will look different depending on the queueing schemes used by your own HPC. So talk to your server administrator/IT folks about this before you set up a long run! Something like:

```bash
IMa3 -i verustrog200_ima2p.u -o example -b1000 -l100 -s123423 -r25 -g priors_verustrog_ima3.txt -p4 -hn10 -ha0.99 -hb0.80
```

5) Note that this is a very small run!

Let’s look at the output files produced (also see sample output file provided for a long run), and understand how to interpret these results, and generate your own plots based on the M mode run, then based on the L mode run.

6) Let’s discuss some possible models that can be tested using the LLR test of Nielsen and Wakeley 2001.

### **IMGui and IMfig programs:**

More recently, Jared Knoblauch and I developed a series of programs that will allow you to perform these analyses using a GUI, or a graphical user interface, developed as a standalone “app” or software for your PC/Mac/Unix machine. You can read more about this program in our recent publication, Knoblauch, Sethuraman and Hey 2017 (MBE) here: [https://doi.org/10.1093/molbev/msw252](https://doi.org/10.1093/molbev/msw252)

The code/executables can be downloaded here: [https://github.com/jaredgk/IMgui-electron-packages](https://github.com/jaredgk/IMgui-electron-packages)

IMGui incorporates IMfig into its interface, and therefore can be used instead of having to learn how to tweak Python code for IMfig!