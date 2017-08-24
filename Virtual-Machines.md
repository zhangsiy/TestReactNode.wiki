### Virtual Box

Note!: VirtualBox does not support nested virtualization, at least for Hyper-V, hence cannot do Windows Docker Container in VMs.

#### Windows 10 Setup

* Spin up a VM with Windows 10 the normal way
* Install the VirtualBox Guest additions
  * On VB menu, Devices -> Insert Guest Additions Disk
  * Go to My Computer and double click on the simulated disk to run
  * Reboot and log into Windows
* Now the screen should be full-sized with in a few seconds

### VMWare Workstation Player

* Spin up a Windows 10 guest the normal way, make sure you have at least
  * 2 cores
  * 4GB RAM
* Install VMWare tool
  * "D:\setup.exe" (assuming D is the drive letter mounted on the VM)
* Configure the VM to support nested Virtualization
  * turn off the guest
  * go to settings
  * Go to processors
  * For mode dropdown select vt-x and ept
  * Check the box
* Start the guest
* Go to control panel -> programs -> turn on windows features -> make sure Hyper-V and its sub components are checked
* After restart then Docker should be ready to get installed and used.

### Common Setup
* Install Docker
  * Once docker engine able to start, right click the docker icon in the task tray, and select "Switch to Windows Container"
* Install Chocolatey
  * Open Powershell with admin rights
  * `Set-ExecutionPolicy Bypass`
  * `iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))`
* Install chocolatey packages
  * choco install -y git
  * choco install -y dotnetcore-sdk --version 1.1.1.20170508
  * choco install -y nodejs --version 8.1.2
  * choco install -y notepadplusplus
  * choco install -y awscli
  * choco install -y terraform
* Install npm packages
  * npm install gulp --global
* install Visual Studio 2017, with below workloads at the least
  * .Net Desktop Development
  * ASP.Net and Web development
  * Node.js Development
  * .Net Core Cross Platform Development
* Run `aws configure` to setup AWS CLI with right credentials and region