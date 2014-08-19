1. Create Windows user under which the test will run. The path to Jenkins work dir has to be 
   30 characters maximum. Standard form is: `C:\cygwin64\home\USER\` where USER name is 12 characters
   maximum.
1. Install Cygwin with: openssh (including server), git, cmake, make, perl, python, Latex, gfortran, g++, gcc, doxygen, graphviz, unzip
   This may take an hour. Choose only requested packages, use a server with fast connection (from Czech e.g. Czech or German universities)
1. Install NSIS packging tool [[download]](http://nsis.sourceforge.net/Download)
1. Setup SSH daemon 
    [details here]
    (http://docs.oracle.com/cd/E24628_01/install.121/e22624/preinstall_req_cygwin_ssh.htm)

   1.  Ensure, that OpenSSH and MKSNT are not in use. Edit PATH variable at 
  `My Computer > Properties > Advanced > Edit variables`, remove OpenSSH\bin and `mksnt`. Stop SSH service provided by OpenSSH or MKS: ` My Computer > Manage > Services and applications`

   1. Add `set CYGWIN=binmode ntsec` into `C:\cygwin\Cygwin.bat`.
   1. All setup has to be done from Cygwin shell run as Administrator (in context menu of the Cygwin.bat).
   1. Check installation: run `Cygwin.bat` and `cygrunsrv -h`.
   1. run `ssh-host-config` answers to magic quastions:
	```
	*** Query: Should privilege separation be used? <yes/no>: yes
	*** Query: New local account 'sshd'? <yes/no>: yes
	*** Query: Do you want to install sshd as a service?
	*** Query: <Say "no" if it is already installed as a service> <yes/no>: yes
	*** Query: Enter the value of CYGWIN for the deamon: [] binmode ntsec
	*** Query: Do you want to use a different name? (yes/no) yes
	*** Query: Enter the new user name: ssh_cyg_server
	*** Query: Reenter: ssh_cyg_server
	*** Query: Create new privileged user account 'ssh_cyg_server'? (yes/no) yes
	*** Query: Please enter the password:
	*** Query: Reenter:
	```
   1. Create `Jenkins` windows local user.
   1. Backup `c:\cygwin\etc\passwd`, run
	```
	/bin/mkpasswd -l –u Jenkins >> /etc/passwd 
	```     
   1. start the server with: `cygrunsrv -S sshd` ; or through services configuration page 

1. Register new node in Jenkins. 
   Set `PYTHONPATH=/home/Jenkins/local/lib/python2.7/site-packages`. Set PATH to Java, Latex, and NSIS
   either on the node or in Jenkins configuration of the node. ATTENTION, PATH set in Jenkins configuration
   use no escaping of spaces, thus one can use, e.g. `PATH=/cygwin/c/Program Files/NSIS:/cygwin/c/usr/bin`.
   
1. Install python setup tools:
   ```
   wget http://peak.telecommunity.com/dist/ez_setup.py
   python ez_setup.py --prefix /home/Jenkins/local
   ```
1. use python setup tools to install `grip`
     
   
	