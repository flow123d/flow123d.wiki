Speed of debug builds have big impact on the speed of development. To this end we have the
[issue](https://github.com/flow123d/flow123d/issues/416). This document try to collect some support material in this longterm goal.

# Faster builds using CLANG and CCACHE

Using clang have two advantages:
1. Debug builds are about one quarter faster then GCC builds.
2. It use much less memory so you can employ 8 core parallel build on a 8GB machine without getting stuck due to swapping. That is the case of GCC, where I must use only 5 cores in order to fit into memory and still have problems with responsibility of the sytem.

Further you can use ccache to avoid unnecessary rebuilds even after `make clean-all`.

## Timing of builds
I compare various settings on debug build, using 5 cores, 8GB RAM, timing of
```
make fast-flow123d
```

1. **CCACHE+GCC**
	in config.cmake:
	```
	set (CCACHE_CXX_COMPILER "ccache /usr/bin/g++")	
	```
	first build: **3m 46s**

	second build (after make clean-all): **35s**
	Second build includes ccache overhead and all linking.

2. **CLANG** in config.cmake:
	```
	set (CMAKE_CXX_COMPILER "clang++")
	```
	build: **2m 36s**

3. **CCACHE+CLANG**
	in config.cmake:
	```
	set (CCACHE_CXX_COMPILER "ccache /usr/bin/clang++")
	```
	first build: **2m 44s**

	second build (after make clean-all): **34s**

3. **CCACHE+CLANG (8 cores)**
	build: **2m 17s**