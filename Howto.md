# HPL-GPU and CALDGEMM How-To

* caldgemm: DGEMM Library
* hpl: Our version of hpl. It is called HPL-GPU. Based on hpl 2.0. Customized
* adl3: Tool to set AMD powertune
* lib: Special OpenCL library from AMD for HPL
* tmp/amd-driver-installer-14.50.2.-1006: Special AMD Driver
* memtest: My DMA bandwdith test
* .bashrc: Setup file for environment

## Part 1: Setup:

Edit: `/etc/security/limits.conf`
* Add:
<pre>drohr            -       memlock         unlimited          (drohr is the username)</pre>

Edit: `/etc/X11/xdm/xdm-config`
* Change:
<pre> DisplayManager._0.authorize:    false           (Set to false)

Edit: `/etc/sysconfig/displaymanager`
* Change:
<pre>DISPLAYMANAGER="xdm"
DISPLAYMANAGER_REMOTE_ACCESS="yes"
DISPLAYMANAGER_ROOT_LOGIN_REMOTE="yes"
DISPLAYMANAGER_XSERVER_TCP_PORT_6000_OPEN="yes"</pre>


* Install AMD Driver

* (Create X config file)
<pre>aticonfig --initial --adapter=ALL</pre>

* (Set virtual memory space for GPUs)
<pre>aticonfig --set-pcs-u32=MCIL,VmClientAddressSpaceGB,512</pre>
(512 GB for 512 GB system memory)

Login as drohr:
<pre>
drohr@linux-zsrp:~> cd caldgemm/
drohr@linux-zsrp:~/caldgemm> cd amd_dgemm_hawai
drohr@linux-zsrp:~/caldgemm/amd_dgemm_hawai> make (build AMD DGEMM kernel)
drohr@linux-zsrp:~/caldgemm/amd_dgemm_hawai> cd ..
drohr@linux-zsrp:~/caldgemm> cp config_options.sample config_options.mak
drohr@linux-zsrp:~/caldgemm> cp caldgemm_config.sample caldgemm_config.h
</pre>

* Edit `config_options.mak`: Enable OpenCL, Disable CAL and CUDA, CONFIGURED=1

* Build CALDGEMM
<pre>drohr@linux-zsrp:~/caldgemm> make</pre>

<pre>
drohr@linux-zsrp:~/caldgemm> cd ..
drohr@linux-zsrp:~> cd hpl
drohr@linux-zsrp:~/hpl> ln -s ../caldgemm
drohr@linux-zsrp:~/hpl> cp setup/Make.Generic* .
</pre>

* Edit Make.Generic.Options (HPL configuration file with tuning parameters)
* Disable HPL_CONFIG_MPI=0 in Make.Generic.Options
<pre>drohr@linux-zsrp:~/hpl> ./build.sh</pre>

HPL Runtime Configuration is in `hpl/bin/Generic/HPL.dat`
* In `HPL.dat` set:
 * NBs set to 1920
 * Ns set to: (Ns * Ns * 8) must smaller than system memory, Ns should be multiple of NBs
   * Example: 60 * 1920 = 115200, 115200 * 115200 * 8 = 106 168 320 000 --> 106 GB, OK for 128 GB of system memory, use 115200
 * LOOKAHEADs: set to 2


## Part 2: Set Powertune

Login as root:

* (start x server)
<pre>rcxdm start</pre>
* wait for 10 seconds
<pre>/home/drohr/adl3/atitweak -p 30</pre>
(Will increase TDP by 30%, can set between 0 and 50)
<pre>rcxdm stop</pre>


## Optional Part 3: Monitor GPU Temperature and Clocks:

(You cannot start monitoring, while HPL is running!)
Login as root
<pre>
rcxdm start
while true; do clear && aticonfig --odgc --odgt --adapter=ALL && sleep 2; done
</pre>

## Part 4: Run

Login as drohr
<pre>
drohr@linux-zsrp:~> cd hpl/bin/Generic/
drohr@linux-zsrp:~/hpl/bin/Generic> ./xhpl
</pre>
* You can see the current performance during the run in the line that ends with "System Gflops *******", where ******* is the performance
* Performance result in line: WC26L2C64 ................................ *******
* Verification: IT MUST PRINT "PASSED", otherwise computational error


## Part 5: Set up new system:

Add user drohr on new system
Copy /home/drohr to new system
If username is not drohr: Change variable paths in .bashrc (from /home/drohr to /home/[new_user])
