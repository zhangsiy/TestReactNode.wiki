## Docker

### Basic Concepts
* Container Host
  * The host machine/VM that hosts the container (Docker) engine daemon
* Container engine
  * Docker engine/daemon
  * Docker Engine provides REST API for the client to work with
* Container
  * The running instance facilitated by the engine
* Container image
  * The copy of asset runs in containers
* Container OS Image
  * The base tier of the container image
  * The optimized/stripped down version of the OS
* Container Client
  * Docker Client
  * Provides client access to manage containers. E.g. CLI.
  * Hits the REST API the engine exposes to do all these
* Container Registry
  * Central authority storage of images where can be pushed into and pulled down from
  * Can use owns or can use providers. Docker's default is "Docker Hub"
* Container Repository
  * Like "sub folder" inside Container Registry
  * To organize the images

### Windows Containers
* Supported in Windows 10 with anniversary updates 
  * Can run Linux containers with Linux VM span up in Hyper-V
  * Can switch, via Docker client, to work with Windows Containers
* Supported in Windows Server 2016
* Windows containers use 1 of 2 types of OS base
  * Server Core
  * Nano Server
* Have 2 types
  * Windows Containers: Share the Kernel of the host
  * Hyper-V Containers: Runs Containers inside Hyper-V VMs
    * Require the host to have the role of Hyper-V

#### Setup for .Net Framework Apps
* Pull Docker image that has Windows Server Core 2016 and .Net Framework latest
  * `docker pull microsoft/dotnet-framework`

### Operations

#### Create Image
* With `docker commit`
  * Start a container from a base image available
  * Start customizing the container. e.g. with interactive mode `-it`
  * `docker commit` to bake out an image from the container's current state
* With Docker File
  * `FROM`: The first thing to do. Pull in a base/OS image to start from
    * `FROM microsoft/windowsservercore`
  * `MAINTAINER`: The name of creator/maintainer of the image. This is not mission critical
    * `MAINTAINER @jzhang_test`
  * `RUN`: Execute a command, at the image building time.
    * `RUN PowerShell.exe -Command Install-WindowsFeature Web-Server`
  * `COPY`: Copies file(s) from container host into the location in the image
    * `COPY ./websrc C:/inetpub/wwwroot`
  * `CMD`: Sets a command or process that will run each time a container is run from the image
    * `CMD ["powershell"]`

### Notes

* Problem with mounted volume from host folder
  * Docker achieves this with symbolic link. Some program would try to trace to the upstream of the link, and falsely looking for the folder "C:\ContainerMappedDirectory", which lives on the host, and hence would yield folder not found problems.
  * An example is "npm install".
  * Hence this makes it difficult to mount more than the pure code folder for quick development time build/run, without rebuilding images every time.