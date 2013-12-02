When you try to debug one process of Flow123d, then it is quite simple. When you want to debug multiprocess variant of Flow123d, then it is more tricky. You can try to use some tool like Total View, but not all developers can use this software.

If you are familiar with gdb command tool, then you can debug Flow123d with standard Linux tools. When you want to debug Flow123d with two processes using flow.con configuration file, then you have to type following command:

	
	echo "run" > /tmp/cmds.txt && ../../bin/mpiexec -np 2 xterm -e gdb -x /tmp/cmds.txt --args \
	    ../../bin/flow123d -o output -s flow.con
	

BTW: you have to have package with xterm terminal installed.