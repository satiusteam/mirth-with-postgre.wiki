Step 1: Update and Install Required Packages

sudo apt-get update

sudo apt install build-essential gcc dirmngr ca-certificates software-properties-common apt-transport-https dkms curl -y

These commands update the package list and install necessary packages for building and installing CUDA drivers.

Step 2: Add NVIDIA Public Key

curl -fsSL https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/3bf863cc.pub | sudo gpg --dearmor | sudo tee /usr/share/keyrings/nvidia-drivers.gpg > /dev/null 2>&1

This command downloads the NVIDIA public key and adds it to the system’s GPG keyring.

Step 3: Add NVIDIA Repository

echo 'deb [signed-by=/usr/share/keyrings/nvidia-drivers.gpg] https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/ /' | sudo tee /etc/apt/sources.list.d/nvidia-drivers.list

This command adds the NVIDIA repository to the system’s sources list.

Step 4: Update Package Index

sudo apt update

This command updates the package index to include the newly added repository.

Step 5: Install CUDA Drivers

apt search cuda-drivers

sudo apt update

sudo apt install nvidia-driver-580-open

nvidia-smi

These commands search for and install the CUDA drivers.

Step 6: Reboot

sudo reboot

This command restarts the system to ensure that the new packages are applied.

Step 7: Install Ollama

sudo curl -fsSL https://ollama.com/install.sh | sh

ollama pull llama3

These commands download and install Ollama, including pulling the latest version of the model (llama3).

Step 8: Test Ollama Model

Run ollama run llama3

(Optional) Test your installed Ollama model to ensure it is running as expected.

When you’re done testing, exit with /bye

Step 9: Install Open-UI (with Snap)

sudo apt-get install snap

sudo snap install open-webui --beta

These commands install Snap and then install the Open-UI package in beta mode.