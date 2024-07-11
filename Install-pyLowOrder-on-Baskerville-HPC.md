These are instructions to install `pyLowOrder` on the Baskerville HPC.

Follow these steps:

1. Log in to Baskerville
1. Navigate `to /bask/projects/v/vjgo8416-climate/users/<your-username>`
1. Clone the `baskerville` branch of our `pyLowOrder` fork: `git clone --branch baskerville git@github.com:ClimeTrend/pyLowOrder.git`
1. Start an interactive job to run the installation in a compute node. For instance, you can run: `srun --account vjgo8416-climate --qos turing --time 3:0:0 --export=USER,HOME,PATH,TERM --ntasks=36 --nodes=1-1 --pty /bin/bash`, which will start a 3 hour interactive job using all CPUs in a single node.
1. You can verify you are on a compute node by running `hostname`. The output should be a node name that does not contain `login`.
1. Run `module purge`, followed by `module load baskerville`
1. `cd pyLowOrder`
1. `source load_modules.sh`
1. `make nfft` (This will do a local install of NFFT, which is not available as a module in Baskerville)
1. Create a Python virtual environment: `python -m venv --system-site-packages .venv`, and activate it: `source .venv/bin/activate`
1. Run `which pip` to verify you are in the virtual environment
1. Run `make requirements`



