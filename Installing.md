RUMP can be run in any UNIX-like system. Virtual machine (e.g., https://www.virtualbox.org/) is needed if using Windows. [Nextflow](https://www.nextflow.io/) and [Docker](https://www.docker.com/) (or [Singularity](https://singularity.lbl.gov/) if using high-performance computing) are required for this software

1. Clone this repository: 
```
$ git clone https://github.com/lemaslab/RUMP.git
```
2. Move into the repository directory:
```
$ cd RUMP
```
3. Download and [MZmine-2.53](https://github.com/mzmine/mzmine2/releases/download/v2.53/MZmine-2.53-Linux.zip) to the repository
```
wget https://github.com/mzmine/mzmine2/releases/download/v2.53/MZmine-2.53-Linux.zip && unzip MZmine-2.53-Linux.zip && rm MZmine-2.53-Linux.zip
```