## Local development

### Download the source code

If you have [git](https://git-scm.com/) installed, the easiest way to download the source code is using the following command, which will download the entire repository from Github into the current working directory.

```bash
git clone https://github.com/haimingz/vivsim.git
```

If you are not familiar with git, you will have to download the code manually from its home page [here](https://github.com/haimingz/vivsim) on Github. And unzip the archive to the directory you are working in.


### Python installation

VIVSIM is a Python library, meaning you are required to have a Python installation on your machine. Though I have not thoroughly done the compatibility tests, all recent Python versions >= 3.8 should works just fine. 

### Package installation 

It is recommended to use VIVSIM locally in editable mode. Use this command to install VIVSIM:
```bash
pip install -U -e vivsim
```
which will also install the dependencies of VIVSIM, including `JAX`, `numpy`, `matplotlib`, `tqdm`, etc. These dependencies are listed in `pyproject.toml`.

Using the `-U` option means to upgrade the packages if older version of them have already been installed. Using the `-e` option means to install VIVSIM in editable mode, in which Python will only create a symbolic link in the environment pointing to the downloaded source code. The benefit of editable installation is that any changes to the codes would reflect directly in your environment.

### Run an example

Once the installation is finished, you can run an example using the command below.

```bash
python3 vivsim/examples/lid_driven_cavity.py
```

## Google Colab

Run the following command in a cell to use VIVSIM on Google Colab.

```python
!pip install git+https://github.com/haimingz/vivsim
```

## High Performance Computing Center

To execute our code on High Performance Computing (HPC) clusters, we will need to use Singularity containers. 

### Create image file

First, create a singularity image from the definition file `vivsim.def` provided along the source code, using the following command

```bash
cd vivsim
singularity build --fakeroot vivsim.sif vivsim.def
```

After execution, a singularity image file named `vivsim.sif` will be generated. You should upload this image file (about 4.5 GB) to the HPC cluster. 

It should be noted that this image does not contain the VIVSIM package itself but only the Python environment and dependencies of VIVSIM. This is because building, modifying, and uploading the image file is not convenient. We will want to make the image permanent and update the VIVSIM package separately. 

### Prepare scripts

Since VIVSIM is not installed in the image, we will need to make it accessible to our script. Therefore, the source code of VIVSIM and the script you want to run should be organized as follows

```
working directory/
├── vivsim/
│   ├── __init__.py
│   ├── dyn.py
│   ├── ib.py
│   ├── lbm.py
│   └── ...
├── your_script.py
└── vivsim.sif

```

### Run scripts in container

```bash
singularity exec --nv vivsim.sif python3 your_script.py
```
In this command `--nv` option is necessary if you want access to Nvidia GPU. 