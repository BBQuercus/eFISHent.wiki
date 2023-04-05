# General notes
* All paths have to be linux compatible (e.g. `/tungstenfs/scratch`)
* All-caps names below have to be replaced by the applicable real name
* All reference genomes are already prebuilt at `/tungstenfs/scratch/gchao/efishent/GENOME`
* Since the output files of eFISHent are created wherever it is run, please navigate to your own directory to avoid cluttering the group

# Instructions
1. Open any terminal application
1. Connect to one of the servers
    * `ssh USERNAME@SERVER.fmi.ch`
    * The servers should be xenon7 or xenon8
    * Use the same server every time to avoid installing things multiple times
1. Enter FMI password
1. Navigate to the scratch drive
    * `cd /tungstenfs/scratch/gchao/USERNAME`
1. Download and install miniconda
    * `wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh`
    * `sh Miniconda3-latest-Linux-x86_64.sh`
    * Press ENTER to navigate through the license agreement
    * Accept license terms (`yes`)
    * Change installation location to `/tungstenfs/scratch/gchao/USERNAME/miniconda`
    * Initialize Miniconda (`yes`)
1. You should now have a conda environment indicator in the terminal (`base`)
1. Follow the normal [installation instructions for eFISHent](https://github.com/BBQuercus/eFISHent/wiki#installation)
    ```bash
    # Create an environment and install all dependencies (e.g. python)
    conda env create bbquercus/efishent  

    # Activate environment
    conda activate efishent

    # Install efishent via pypi
    pip install efishent
    ```
    * Activate the environment (`conda activate efishent`) every time you log on, ensuring the environment indicator says (`efishent`)
1. Both xenon7 and xenon8 have 96 cores that **could** be used in the `--threads` argument
    * Please do not use all cores (max. 48) or use nice (prefix the eFISHent command with `nice -n19`) to promote fair usage
    * Check resource usage with `htop`
1. Multiple genes/commands can be chained with `;` or typical [bash syntax](https://www.gnu.org/software/bash/manual/bash.html)