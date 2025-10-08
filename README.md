# Snellius Usage guide


### Accessing the Reserved MCS Department GPU Node

To get started, you'll launch a Visual Studio Code session on the Snellius supercomputer. This gives you free access to **half of an NVIDIA A100 GPU** with 40GB of VRAM, reserved specifically for the MCS department.

1.  Go to the Snellius OnDemand portal: https://ondemand.snellius.surf.nl/
2.  Choose **VSCode** from the list of interactive apps.
3.  Configure your session using the settings shown in the image below to use the free reserved node.

<img width="1244" height="893" alt="image" src="https://github.com/user-attachments/assets/b18d7e6b-a1f0-4706-817e-4218068c0ec2" />


***
* You can request the node for **more than one hour** if needed.
* You can use other partitions, but be aware that doing so will consume your personal compute credits. The MCS department's reserved node is the only one that is free of charge.
* For more info on the other nodes and their price [Snellius partitions and accounting](https://servicedesk.surf.nl/wiki/spaces/WIKI/pages/30660209/Snellius+partitions+and+accounting).

***

### Setting Up Your Python Environment

Once your VS Code session is running, open a terminal and run the commands below. This sequence loads the correct Python version and sets up an isolated virtual environment for your project, which is a highly recommended practice.

```bash
# Load the 2024 and 2025 software stacks
ml load 2024 2025

# Load a specific version of Python
ml load Python/3.12.3-GCCcore-13.3.0

# Create a new virtual environment named '.venv'
python -m venv .venv

# Activate the virtual environment
source .venv/bin/activate

# Install the necessary Python packages
pip install transformers accelerate torch torchvision
