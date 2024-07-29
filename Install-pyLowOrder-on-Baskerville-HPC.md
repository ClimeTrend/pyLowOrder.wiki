These are instructions to install `pyLowOrder` on the Baskerville HPC.

These instructions should result in downloading and installing MKL from Intel, which is important for the best performance and not installed on Baskerville already.  The 'offline' version of the installer is needed for Baskerville (in `options.cfg`).

The  installation is quite large - make sure you are installing it within the project space (`/bask/projects/v/vjgo8416-climate/users/<your-username>/`), rather than your home directory.

Follow these steps to install and compile:

1. Log in to Baskerville
1. Navigate to `/bask/projects/v/vjgo8416-climate/users/<your-username>`. If you don't have a folder with your username, create a folder `<your-username>` there.
1. Clone the `baskerville` branch of our `pyLowOrder` fork: `git clone --branch baskerville git@github.com:ClimeTrend/pyLowOrder.git` (if you are connecting to GitHub via SSH) or `git clone --branch baskerville https://github.com/ClimeTrend/pyLowOrder.git` (if you are connecting via HTTPS)
1. Start an interactive job to run the installation in a compute node. For instance, you can run: `srun --account vjgo8416-climate --qos turing --time 3:0:0 --export=USER,HOME,PATH,TERM --ntasks=18 --nodes=1-1 --pty /bin/bash`, which will start a 3 hour interactive job using 18 CPUs in a single node.
1. You can verify you are on a compute node by running `hostname`. The output should be a node name that does not contain `login`.
1. Run `module purge`, followed by `module load baskerville`
1. `cd pyLowOrder`
1. `source load_modules.sh`
1. Create a Python virtual environment: `python -m venv --system-site-packages .venv`, and activate it: `source .venv/bin/activate`
1. Run `which pip` to verify you are in the virtual environment
1. Update pip with `pip install --upgrade pip`
1. Word of advice: before running `make deps` below, make sure you have accessed the project folder via `cd /bask/projects/v/vjgo8416-climate` and NOT via the symlink in your home directory (otherwise, it will try to install stuff in your home directory)
1. Run `make deps requirements` to install the bundled dependencies (may take some time) and Python requirements
1. Run `make python` to compile (`make cleanall` to uncompile - currently need uncompiled version to run opt DMD)
1. Run `make install` to install the tool
1. Run `pip uninstall h5py`
1. Finally, run `CC=mpicc HDF5_MPI="ON" pip install --no-binary=h5py h5py` to install `h5py` with parallel support
1. Test the installation by running `mpiexec -n 2 python Examples/example_SVD.py`


And once installed...

1. Log in to Baskerville
1. Navigate to `/bask/projects/v/vjgo8416-climate/users/<your-username>/pyLowOrder` Replace with your username
1. Start an interactive job to run the installation in a compute node. For instance, you can run: `srun --account vjgo8416-climate --qos turing --time 3:0:0 --export=USER,HOME,PATH,TERM --ntasks=18 --nodes=1-1 --pty /bin/bash`, which will start a 3 hour interactive job using 18 CPUs in a single node.
1. `source load_modules.sh`
1. Activate the python environment: `source .venv/bin/activate`
1. Test the installation by running `mpiexec -n 2 python Examples/example_SVD.py`


### Installing MapPlotter

[MapPlotter](https://github.com/ArnauMiro/MapPlotter) is used by `pyLOM` to plot spatial modes on a world map. Follow these steps to install it:

1. Navigate to `/bask/projects/v/vjgo8416-climate/users/<your-username>`
1. Clone our fork of MapPlotter: `git clone git@github.com:ClimeTrend/MapPlotter.git`
1. Activate the Python virtual environment you created for `pyLowOrder` following the instructions above (also make sure you have run `source load_modules.sh`)
1. Inside the `MapPlotter` repo, run `make install_dev`

That's it, you can now use `MapPlotter` with `pyLOM`.




