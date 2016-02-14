## Setup Windows 2016 TP4 VM
- `git clone https://github.com/StefanScherer/packer-windows`
- `cd packer-windows`
- `packer build --only=virtualbox-iso windows_2016_docker.json`
- `vagrant box add windows_2016_docker windows_2016_docker_vmware.box`
- `vagrant up`
- Reference
  - https://github.com/joefitzgerald/packer-windows
  - https://github.com/StefanScherer/packer-windows
  - https://github.com/StefanScherer/docker-windows-box

## Setup SQL Server Express
- `git clone https://github.com/brogersyh/Dockerfiles-for-windows`
- `docker build -t sqlexpress ./sqlexpress`
- `docker run -d -p 1433:1433 sqlexpress`
- http://26thcentury.com/2016/01/03/dockerfile-to-create-sql-server-express-windows-container-image/

## Other Dockerfiles for Windows
- https://github.com/brogersyh/Dockerfiles-for-windows
- https://github.com/StefanScherer/dockerfiles-windows

## Reference
- https://msdn.microsoft.com/en-us/virtualization/windowscontainers/quick_start/container_setup?f=255&MSPPError=-2147217396
- https://blogs.msdn.microsoft.com/virtual_pc_guy/2015/08/20/do-you-need-hyper-v-to-try-windows-containers/