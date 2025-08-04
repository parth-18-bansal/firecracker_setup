A) To Check that system can run the firecracker or not.
  1. git clone https://github.com/firecracker-microvm/firecracker.git
  2. cd firecracker
  3. tools/devtool checkenv
Note: For this swap, KSM should be disabled.

B) Linux system is requrired for this. On Windows or Mac it can be run through WSL or Linux VM (nested VM)

C) Firecracker requires read/write access to /dev/kvm exposed by the KVM module. 
  1. sudo usermod -aG kvm parth
Here we are adding the parth user to the kvm group. kvm group contains those users that have access to the read and write to /dev/kvm module.
