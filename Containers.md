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