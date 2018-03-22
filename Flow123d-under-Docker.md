# Installing docker

Installation steps are very thoroughly described at [official pages](https://docs.docker.com/engine/installation/) for all major platforms:
[Linux](https://docs.docker.com/engine/installation/linux/), [Windows](https://docs.docker.com/engine/installation/windows/) and [Mac OS X](https://docs.docker.com/engine/installation/mac/). Even thou there exists non official repositories which contain docker (such as `docker.io` for ubuntu) it is recomended to install docker-engine from official pages.

## Additional install steps
On Linux only root can control docker by default. This can however be changed by adding `user` to group `docker` (logout and login required, *possible solution [here](http://superuser.com/questions/272061/reload-a-linux-users-group-assignments-without-logging-out)*):
```bash
sudo groupadd docker                # create group if not exists
sudo gpasswd -a USER-NAME docker    # add user USER-NAME to group docker
sudo service docker restart         # restart service

# logout and login for this to take an affect
# or try following:
# exec su -l $USER
```

# Understanding docker

## The Docker deamon
the Docker daemon runs on a host machine. The user does not directly interact with the daemon, but instead through the Docker client.

## The Docker client
The Docker client, in the form of the docker binary, is the primary user interface to Docker. It accepts commands from the user and communicates back and forth with a Docker daemon.

## The Docker Image
A Docker image is a read-only template. For example, an image could contain an Ubuntu operating system with Apache and your web application installed. **Images are used to create Docker containers**.

## The Docker Container
Each container is created from a **Docker image**. Docker containers can be run, started, stopped, moved, and deleted. Can be imagined as another layer on top of docker image.


### Example
Shipping software flow123d can be done using `images`. User downloads image which contains several layers. Starting with operating system then necessary libraries and finally compiled flow123d software. In order to run flow123d software we have to run image first. This will create container in which there will be extra layer on top for the current session. If Containers are independent thus running another container from the *same* image will not interrupt firsts container execution.

|    |  *Image*  |   |    |    *Container*    |
|:--:|:---------:|:-:|:--:|:-----------------:|
|    |           |   | 4. |**current session**|
| 3. |  Flow123d |   | 3. |      Flow123d     |
| 2. | libraries |   | 2. |     libraries     |
| 1. |   ubuntu  |   | 1. |       ubuntu      |


# Volumes

IO communication from `host` to `container` and vice versa can be done using volumes. Although its possible so copy single files using command [`docker cp`](https://docs.docker.com/v1.8/reference/commandline/cp/) its more convenient to mount entire directory when dealing with multiple files: 

```
+------------+           +----------+
| Container  |           |   Host   |
+-----+------+           +----+-----+
      |                       |
      |                 mount | volume
      |                       |
      |   +---------------+   |
      +-->| shared volume |<--+
          +---------------+
```

Docker allows mounting multiple volumes (by default with read-write access). To mount a volume specify flag `-v` in `docker run` command, `-v HOST-PATH:CONTAINER-PATH`:

```sh
me@localhost MINGW64 ~
$ docker run -ti --rm -v /c/Users/Jan-Hybs/:/home/windows ubuntu:14.04
root@7200dc711c05:/# ll /home/
total 24
drwxr-xr-x  3 root root   4096 Aug 31 18:10 ./
drwxr-xr-x 35 root root   4096 Aug 31 18:10 ../
drwxrwxrwx  1 1000 staff 16384 Aug 31 17:47 windows/
```

# Working with Docker

## How to run and a container
In order to run an container we first must have image available. Docker offers image hosting service which enables user to download many images from the internet. 
For example if we want to run `ubuntu version 14.04` we will execute:
```
docker run -ti ubuntu:14.04
```
This command will tries to find image `ubuntu:14.04` on local, if it doesn't exists it will download image from docker hub registry:
```
Unable to find image 'ubuntu:14.04' locally
14.04: Pulling from library/ubuntu

862a3e9af0ae: Pull complete
6498e51874bf: Pull complete
159ebdd1959b: Pull complete
0fdbedd3771a: Pull complete
7a1f7116d1e3: Pull complete
Digest: sha256:5b5d48912298181c3c80086e7d3982029b288678fccabf2265899199c24d7f89
Status: Downloaded newer image for ubuntu:14.04
```

and thanks to flags `-t` (assigns a pseudo-tty or terminal inside the new container) and `-i` (allows you to make an interactive connection by grabbing the standard in (STDIN) of the container) we will be in terminal of `ubuntu` version 14.04.

---

**Every container and image has unique ID by which is referenced**. In this case random hash id assigned was `b172ecf6d938` which is only the beginning, full ID in this case was `b172ecf6d938191ec38c01b32cfab01884896171b5dea75d2517e7c592435855`

```sh
root@b172ecf6d938:/# cat /etc/*release | grep ID
DISTRIB_ID=Ubuntu
ID=ubuntu
ID_LIKE=debian
VERSION_ID="14.04"
root@b172ecf6d938:/#
```

## How to install images

Docker images can be built using `docker build` command. To build appropriate images for project `flow123d` clone the [docker-config](https://github.com/flow123d/docker-config) repository using `git clone` command:

```sh
git clone https://github.com/flow123d/docker-config.git
```

All images can be build from `Dockerfile`. A `Dockerfile` is a text document that contains all the commands a user could call on the command line to assemble an image. For project `flow123d` all necessary `Dockerfiles` are located in `dockerfiles` (in repository `docker-config`).

To understand what each image contains head to [README](https://github.com/flow123d/docker-config/tree/master/dockerfiles) in `docker-config`.

To build `flow123d/base` image use handy makefile which contains all rules:

```sh
cd docker-config/dockerfiles/
make base
```

and you will see something like this:

```

me@localhost MINGW64 ~/Documents/projects
$ cd docker-config/dockerfiles/

me@localhost MINGW64 ~/Documents/projects/docker-config/dockerfiles (master)
$ docker build --tag flow123d/base base
Sending build context to Docker daemon 2.048 kB
Step 1 : FROM ubuntu:16.04
16.04: Pulling from library/ubuntu

82659f8f1b76: Download complete
c19118ca682d: Download complete
8296858250fe: Download complete
24e0251a0e2c: Download complete
...
---> d82f9614bc59
Successfully built d82f9614bc59
```

And on your computer there will be new image available: 
```
$ docker images
REPOSITORY        TAG       IMAGE ID       CREATED        SIZE
flow123d/base     latest    d82f9614bc59   2 minutes ago  196.6 MB
ubuntu            16.04     bd3d4369aebc   9 days ago     126.6 MB
flow/install      master    0d661e3313ee   12 weeks ago   2.208 GB
```

To manually build image without makefile run following in dockerfiles directory:

```sh
docker build --tag flow123d/base base
```

The command above will assemble image which is described in [docker-config/dockerfiles/base/Dockerfile](https://github.com/flow123d/docker-config/blob/master/dockerfiles/base/Dockerfile) and tags it as `flow123d/base`.

## How to load image from file

Shipping flow123d will be done using image file. To load image into your local hub registry. If we want to run image named `my-image` we execute:

```sh
me@localhost MINGW64 ~
$ docker run -ti --rm my-image

Unable to find image 'my-image:latest' locally
Pulling repository docker.io/library/my-image
C:\Program Files\Docker Toolbox\docker.exe: Error: image library/my-image not found.
See 'C:\Program Files\Docker Toolbox\docker.exe run --help'.
```

and should get error since no such image exists at official repository. In order to load our own image to local repository, we do following:
1) download image (`tar.gz` archive) from the internet
2) load image to repository using `load` command:

```sh
me@localhost  MINGW64 ~
$ docker load < myimage.tar.gz

me@localhost  MINGW64 ~
$ docker run -ti --rm my-image
root@d870d4e8e90c:/# whoami
root
root@d870d4e8e90c:/#
```

## Creating custom image

In order to create custom image or **extend existing image** we use command `docker commit`.

First we start by running existing image:

```sh
jan-hybs@janhybs ~ $ docker run -ti --rm flow123d/flow-libs-dev-dbg:latest
```

And run some commands (or do something we want to preserve permanently) in this case we create directory in home dir:

```sh
root@7c8a1255f50f:/# ls -la /home/
total 8
drwxr-xr-x  2 root root 4096 Apr 12 20:14 .
drwxr-xr-x 70 root root 4096 Sep  5 11:51 ..
root@7c8a1255f50f:/# mkdir /home/foo
root@7c8a1255f50f:/# ls -la /home/
total 12
drwxr-xr-x  3 root root 4096 Sep  5 11:52 .
drwxr-xr-x 71 root root 4096 Sep  5 11:52 ..
drwxr-xr-x  2 root root 4096 Sep  5 11:52 foo
```

**We do not exit container** but we open new terminal in which we commit changes we've done. In this case we use container ID (unique id assigned to every container or image) and we create new image with name `flow123d/flow-libs-dev-dbg:v1`.
Naming convention is following `<user>/<repository>:<version>`. If no `version` is specified it is automatically set to `latest`. In this case ve create new version of image `flow123d/flow-libs-dev-dbg` so that we keep original image intact. We can also overwrite image completely.

```sh
jan-hybs@janhybs ~ $ docker commit 7c8a1255f50f flow123d/flow-libs-dev-dbg:v1
sha256:fc848e9f701e1e3997603dc1ee5033bc4c01c7962fdbec319d00b9cd43f015f2
```

After commit we can terminate running container. If we run new container from image `flow123d/flow-libs-dev-dbg:v1` we will see that our work was saved:

```sh
root@7c8a1255f50f:/# exit

jan-hybs@janhybs ~ $ docker run -ti --rm flow123d/flow-libs-dev-dbg:v1 
root@e8699a70e1fb:/# ls -la /home/
total 12
drwxr-xr-x  3 root root 4096 Sep  5 11:52 .
drwxr-xr-x 71 root root 4096 Sep  5 12:05 ..
drwxr-xr-x  2 root root 4096 Sep  5 11:52 foo
```

## Removing old images and containers

By default Docker does not remove old containers, this can be changed with flag `--rm` during docker run execution:
```
$ docker run -ti --rm my-image
root@d870d4e8e90c:/# 
```
If we exit terminal there will be no remains after container. If we do no specify flag `--rm` we will have to remove remains late manually by calling `docker rm <container-id>`.

Important fact is that **only changes made inside container will take place on disk due to layering**. 

### Listing images and containers

To delete image or container we need to know their ID. To list all images execute command `docker images`:
```
$ docker images

REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
my-image            latest              36be0a3800ab        13 minutes ago      188 MB
ubuntu              14.04               4a725d3b3b1c        4 days ago          188 MB
```

To list all **running** containers execute command `docker ps`:
```
$ docker ps
CONTAINER ID      IMAGE             COMMAND           CREATED           STATUS                       NAMES
a0274d2c76ec      ubuntu:14.04      "/bin/bash"       6 minutes ago     Up 6 minutes                 awesome_leavitt
```

To list **all** containers execute command `docker ps ` with flag `-a`:
```
$ docker ps -a
CONTAINER ID      IMAGE             COMMAND           CREATED           STATUS                       NAMES
a0274d2c76ec      ubuntu:14.04      "/bin/bash"       7 minutes ago     Up 7 minutes                 awesome_leavitt
8c0ee3cc4706      my-image          "/bin/bash"       8 minutes ago     Exited (0) 8 minutes ago     suspicious_snyder
```

Deleting image can be done using command `docker rmi <image-id>` and deleting container can be done using command `docker rm <container-id>`. Note: if name is present, we can use name instead of id.

### Safe disk space
Docker use caches for containers which occupy disk space even if containers are deleted 
(not displayed by `docker ps`). This is especially problem when docker run in a virtual machine with limited disk space. Further explanation and cleanup procedure 
[here](https://bobcares.com/blog/how-to-clear-docker-cache-and-save-disk-space/).


# Developing under Docker

Easiest way to develop under Docker environment is to `mount` project you want to work on. This can be easily done by flag '-v' in `docker run` command. Following command will mount whole home directory to docker so all files can be easily accessed.

<pre>
jan-hybs@janhybs ~ $ whoami
jan-hybs
jan-hybs@janhybs ~ $ docker run -ti --rm <strong>-v /home/jan-hybs/:/home/jan-hybs</strong> flow123d/base
root@bb8eaaa6f3aa:/# 
</pre>

## Running and debugging in Docker from Eclipse CDT
1. Install [Docker Tooling from Linux Tools](https://marketplace.eclipse.org/content/eclipse-docker-tooling). Available for editions: Mars, Neon, Oxygen. [User Guide](http://wiki.eclipse.org/Linux_Tools_Project/Docker_Tooling/User_Guide). Version for Neon didn't work for me due to some conflicts with other plugins. Oxygen version runs smoothly automatically detecting default docker daemon.
2. Open Docker Explorer window and make sure the docker daemon is connected and your container is running.
3. Install `C++ Docker Container Lunch Support" from `http://download.eclipse.org/releases/oxygen`.
   ... what a surprise Docker Tooling is available here as well, but not under Linux Tools.
4. Use `Run > Debug configurations` to setup execution of flow123d under docker container. Must export the workspace and set path to the executable under the `build_tree`. 


## How to not be root

While in docker by default you are `root`. If you mount any volume using flag `-v` you are still root so file permissions on mounted volume can change to `root`. 

### Solution 1
To change default user we can specify flag `-u` during command `docker run`. We supply your user id and group id `-u <uid>:<gid>`. To obtain your `uid` and `gid` simply run `id -u` and `id -g` (for group)

One liner to specify your `uid` and `gid`:
```
docker run -u $(id -u):$(id -g) -ti --rm image-name
```

This will force to work under your `uid` and `gid` so privileged will be kept. Operating system however does not know any user with such `uid` and `gid` so that may cause warnings:

<pre>
jan-hybs@janhybs ~ $ docker run -u $(id -u):$(id -g) -ti --rm flow123d/base
groups: cannot find name for group ID 1000
I have no name!@c09da951ad61:/$ whoami
whoami: cannot find name for user ID 1000
</pre>

And since user does not have home dir either other tools that rely on this may show other warnings:
```
I have no name!@88bc7cb03f66:/home$ mpiexec -np 2 pwd
--------------------------------------------------------------------------
Open MPI was unable to obtain the username in order to create a path
for its required temporary directories.  This type of error is usually
caused by a transient failure of network-based authentication services
(e.g., LDAP or NIS failure due to network congestion), but can also be
an indication of system misconfiguration.

Please consult your system administrator about these issues and try
again.
--------------------------------------------------------------------------
/home
/home
[88bc7cb03f66:00025] 3 more processes have sent help message help-orte-runtime.txt / orte:session:dir:nopwname
[88bc7cb03f66:00025] Set MCA parameter "orte_base_help_aggregate" to 0 to see all help / error messages
```

### Solution 2

Other solution create new user in docker as `root` but after that switched to that user which posses same `uid` and `gid`.
First we get our `uid` and `gid` before running `docker run`:

```
jan-hybs@janhybs ~ $ id -u
1000
jan-hybs@janhybs ~ $ id -g
1000
```

But after running usual `docker run` we add new user (and new group) which has same `uid` as current user (`addsuer`) and then switch into that account (command `su`).

```sh
jan-hybs@janhybs ~ $ docker run -ti --rm flow123d/base-build

root@81afaab05f6b:/# addgroup --gid 1000 me
Adding group 'me' (GID 1000) ...
Done.

root@81afaab05f6b:/# adduser --home /home/me --shell /bin/bash --uid 1000 --gid 1000 --disabled-password --system me
Adding system user 'me' (UID 1000) ...
Adding new user 'me' (UID 1000) with group 'me' ...
Creating home directory '/home/me' ...

root@81afaab05f6b:/# su me
me@81afaab05f6b:/$ 
```

Or combining with solution 1:
```sh
docker run -u $(id -u):$(id -g) -ti --rm flow123d/base
me@81afaab05f6b:/$ 
```

All tools will now work properly but you are required to call one command after entering docker.
```
me@81afaab05f6b:/home$ whoami
me
me@81afaab05f6b:/home$ mpiexec -np 2 pwd
/home
/home
me@81afaab05f6b:/home$ 
```

To add new user use following command:
```
adduser --home /home/me --shell /bin/bash --uid 1000 --gid 1000 --disabled-password --system me
```

## Running graphical programs under docker (Linux)

In order to run GUI applications inside a docker container in Linux/unix systems, one has to pass the environment variable DISPLAY as well as the directory /tmp/.X11-unix:

```sh
$ docker run -v "/tmp/.X11-unix":"/tmp/.X11-unix" -e DISPLAY="${DISPLAY}" ubuntu
```

## Resources in docker

When running container you can also specify [constrains on resources](https://docs.docker.com/engine/reference/run/#/runtime-constraints-on-resources) (such as cpu and memory):


Example: set memory limit and disable swap memory limit, this means the processes in the container can use 300M memory and as much swap memory as they need (if the host supports swap memory).
```sh
$ docker run -it -m 300M --memory-swap -1 ubuntu:14.04 /bin/bash
```


## Windows 

In Windows constrains will be uphelp if and only if constrains set on image `default` in VirtualBox are sufficient:

In this example maximum memory allowed is 1 GiB. Using flag `-m` will only work for values under 1GB:

![Limits in Windows](http://i.imgur.com/TjiEQEb.png)

You can manually increase this value but it is not recommended to use value greater then half of your total memory size.


# Installing Flow123d

With docker, installation on all platforms is more comfortable. It will consist of importing `docker image` into your `docker environment`.

## Windows

Docker under system Windows uses virtualization software (such as `VirtualBox`). Flow123d installation file conveniently contains all necessary files. Flow123d can be installed by following these steps:

  1. Navigate to flow123d `docker-image` [repository site](http://flow.nti.tul.cz/docker-images/) and download desired version of Flow123d. For system Windows, download `zip` file having name like this: `Flow123d-docker-windows.zip`

  2. Unpack downloaded file to your desired location. File structure inside `zip` file is following:
  ```
   - bin             <dir>
   - libs            <dir>
   - install.bat
   - uninstall.bat
  ```

  3. Run `install.bat`. Installation will now differ depending whether your system contains [`docker-toolbox`](https://www.docker.com/products/docker-toolbox):

   1. If your system **does not contain** `docker-toolbox` it will be installed for you. After `docker-toolbox` is installed you need to run `install.bat` again (in order to take effect). *That is step `3.ii.`*

   2. If your system **does contain** `docker-toolbox` you need to run `install.bat` only once. Installation may take *several minutes* (depending on your machine) as `docker-image` is imported into your system.

### Using Flow123d on Windows

After Flow123d is installed use flow123d `bat` file located in `bin/flow123d.bat` to enter bash terminal:

```sh
Starting "default"...
Machine "default" is already running.
Honza@flow123d:/$
```

**Note: ** if it is your first time running `flow123d.bat` after reboot, it will take about one minute to start virtual machine and you will see something like this:

```sh
Starting "default"...
(default) Check network to re-create if needed...
(default) Waiting for an IP...
Machine "default" was started.
Waiting for SSH to be available...
Detecting the provisioner...
Started machines may have new IP addresses. You may need to re-run the `docker-machine env` command.
Honza@flow123d:/$
```

Once you are in bash terminal you can access software `flow123d` simply by calling `flow123d`:

```sh
Honza@flow123d:/cwd$ flow123d --version
00:00:00.009      This is Flow123d, version 2.0.0 revision: release_1.8.2-2440-g5db8157
00:00:00.009      Branch: master
                  Build: Oct 19 2016, 13:10:49 flags: -g -O0 -Wall -Wno-unused-local-typedefs -std=c++11
                  Fetch URL:  https://github.com/jbrezmorf/flow123d.git
Honza@flow123d:/cwd$
```


### Limitations
By default your current directory (from which you executed `flow123d.bat`) will be shared with virtual machine. Virtual machine has access only to files and folders located in user folder (e.g. `C:/Users/`). This means that everything which is located in folder `C:/Users/` (and its sub folders) can be shared with virtual machine.

When you start `flow123d.bat` you will automatically enter folder `/cwd` which is your current working directory (if you run `flow123d.bat` outside `C:/Users/`, folder `/cwd` will be empty). Software Flow123d is installed in `/opt/flow123d/flow123d`.


### Optimizations

Virtual Machine has by default limited access to resources (such as CPU, and memory). This may cause flow123d to be running slow (due to limited resources and swapping). Specially by running in parallel. In following example we are running test with `mpi size` 2 which will introduce swapping, program will be drastically slower. Test which should take couple of seconds will run with `mpi size` 2 almost 45 sec:

```sh
Honza@flow123d:/$ cd /opt/flow123d/flow123d/tests
Honza@flow123d:/opt/flow123d/flow123d/tests$ ./runtest 10_darcy/01_source.yaml -n 2 -t 60
Python 2.7.12 (default, Jul  1 2016, 15:12:24) [GCC 5.4.0 20160609], /usr/bin/python2.7
CWD: /opt/flow123d/flow123d/tests, USER: Honza
--------------------------------------------------------------------------------
Found 1 yaml file/s
Running in LOCAL mode
Running 1 cases (excluding all tags in set ['disabled'])
------------------------------------------------------------
Case 01 of 01
Running: 2 x 10_darcy/01_source
Done    | elapsed time 0:00:42:118
    Comparison: 01 of 03 | 10_darcy: 01_source/flow.pvd (0.22kB)
    Comparison: 02 of 03 | 10_darcy: 01_source/flow/flow-000000.vtu (0.63MB)
    Comparison: 03 of 03 | 10_darcy: 01_source/water_balance.txt (0.32kB)
------------------------------------------------------------
Summary:
    [ PASSED ]  | 2 x 10_darcy/01_source                        [42.76 sec]
    ------------------------------------------------------------
    [ PASSED ]  | passed=1, failed=0, skipped=0 in [42.76 sec]
```

By increasing RAM and number of CPU cores available for virtual machine we can reduce runtime from `[42.76 sec]` to `[ 3.19 sec]` in this example (this will differ based on your architecture).

The setting for Virtual machine can be changed easily:

  1. [Open VirtualBox](http://i.imgur.com/E9FvsDT.png)
  2. [Shutdown operating system](http://i.imgur.com/yQjJ8V4.png) `default` (which is docker) if it is running otherwise skip to step 3
  3. Right click on `default` -> `Settings...`
  4. Go to `System`, tab `Motherboard` and use slider to [increase memory available for VM](http://i.imgur.com/BEvaQF8.png). Default is 1GB (1024 MB). Increase this value while staying in the green zone. (Several GB will be sufficient).
  5. Go to tab `Processor` and [increase number of CPU](http://i.imgur.com/1wkybBL.png) (if possible) while staying in the green zone.

Now if you run `flow123d.bat`, your virtual machine will be more optimizied.




