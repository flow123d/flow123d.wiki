# Developing flow123d under Eclipse IDE
## IDE installation
- you need CDT (C++ development toolkit) sort of plugin into the general Eclipse IDE

## Import flow123d project
- use Files > Import > Existing Code as Makefile Project

## Configure build under Docker
set the build command like:
`${workspace_loc:/flow123d}/bin/fterm`

with arguments like:
`dbg @3.1.0 -T exec make -j 5 all`


## Running and debugging in Docker from Eclipse CDT
1. Install [Docker Tooling from Linux Tools](https://marketplace.eclipse.org/content/eclipse-docker-tooling). Available for editions: Mars, Neon, Oxygen. [User Guide](http://wiki.eclipse.org/Linux_Tools_Project/Docker_Tooling/User_Guide). Version for Neon didn't work for me due to some conflicts with other plugins. Oxygen version runs smoothly automatically detecting default docker daemon.
2. Open Docker Explorer window and make sure the docker daemon is connected and your container is running.
3. Install `C++ Docker Container Lunch Support" from `http://download.eclipse.org/releases/oxygen`.
   ... what a surprise Docker Tooling is available here as well, but not under Linux Tools.
4. Use `Run > Debug configurations` to setup execution of flow123d under docker container. Must export the workspace and set path to the executable under the `build_tree`. 
