# How to Connect Pycharm to Debug a Remote Docker Container Using the Containers Remote Interpreter on BSD

## Solution #1 (and simpler)

So and mainly, if all its needed is to debug code which is launched inside the docker container, think the best and fastest approach is to:

**1st -** (_Mandatory_) - Use Professional Edition as the Free version doesn't allow remote server debugging on docker.

This is supported by the following compatibility Matrix of pycharm features:

[PyCharm Matrix](https://www.jetbrains.com/pycharm/features/editions_comparison_matrix.html)

**2nd -** Using PyCharm's Debug Server Feature. For me its less troublesome way than accessing remote interpreter via SSH, still and this is a personal opinion which varies from person to person deals with experience of usage.

The drawback on this solution that i find a bit annoying is that for auto-complete and all this kinda of stuff you should have a copy of containers interpreter and mark it as project interpreter (_then works for auto-complete function but not sure if possible to debug code from 3rd party libs in such cases_) or make the containers interpreter files visible to PyCharms (_not tested at all_).

Again note that Python's Debug Server Feature is PyCharms Professional Edition Matrix support.

What should be done for debugging via the Pythons Debug Server?:

**2.1 -**As mentioned in the first hour of conversation on this topic, there is a need to map remote mountpoints or paths to the local PyCharms projects path.

With the above in mind, there is a need to make sure that the directory with your project is added into the container.
It should look like this in the docker file:  

root:/# cd /nex/  
root:/nex# ls -l  
total 20  
drwx------ 19     999 root    4096 Aug 24 08:38 database  
-rw-r--r--  1 wercker wercker 1123 Sep  6 17:42 **docker-compose.yml**  
drwxr-xr-x  4 root    root    4096 Jul 24 17:03 etc  
drwxr-xr-x  2 root    root    4096 Jul 23 00:12 mediafiles  
drwxr-xr-x 10 root    root    4096 Sep  5 02:05 staticfiles  
root:/nex#  ADD . /path/in/container  
 
After adding it to the docker-compose file lets go to the next step.  

**2.2 -** Copy the file pycharm-debug-py3k.egg (from python3x if ver < p3k; then pycharm-debug.egg) from where the directory were pycharm is installed on the host to directory inside the container which should be the container $PYTHONPATH. (`set`) should show
So:  
root:/# which python3  
/usr/bin/python3  
root:/# ls -sl /usr/bin/python3  
0 lrwxrwxrwx 1 root root 9 Mar 23 07:00 /usr/bin/python3 -> python3.5  
root:/# find / -name *.egg  
/usr/local/lib/python3.5/dist-packages/pip-7.1.0-py3.5.egg  
^C  
root:/usr/local/lib/python3.5/dist-packages# ls -l  
total 368  
-rw-r--r-- 1 root staff    235 Sep  5 22:04 easy-install.pth  
drwxr-sr-x 4 root staff   4096 Sep  5 22:04 pip-7.1.0-py3.5.egg  
-rw-r--r-- 1 root staff 361062 Sep  5 22:03 setuptools-18.1-py3.5.egg  
-rw-r--r-- 1 root staff     28 Sep  5 22:03 setuptools.pth  
  
As shown above on the staging server there is no pycharm-debug.egg||**pycharm-debug-p3k.egg** in this case since you guys are using 3.5 version of the interpreter.   
  
The above file can be found inside PyCharm's installation directory and as to be copied to the server where you want to use the debug feature :)  
  
Guys in my case and if your running PyCharm in a non Darwin (Mac/BSD) environment -> C:\Program Files (x86)\JetBrains\PyCharm 2016.2.2\debug-eggs or the 64 bit path C:\Program Files\JetBrains\PyCharm 2016.2.2\debug-eggs  
pycharm-debug.egg  
pycharm-debug-p3k.egg  
  
BSD -> normally /Applications/PyCharm.app/Contents/pycharm-debug.egg  
Each around 900 KB  
  
**2.3 -** Create RUN/Debug configuration for launching Python debug server on the Host as described at "To Configure a remote debug server" section of [JetBrains Docs](https://www.jetbrains.com/pycharm/2016.2/remote-debugging.html#6)  

Port is any hosts port of your choice, but the IP is the address at which host is accessible from the container.  
On the staging server () its as follows:  

root:/usr/local# ifconfig |grep -A6 docker  
**docker0**   Link encap:Ethernet  HWaddr 02:42:4c:6b:76:16  
          inet addr:**172.17.0.1**  Bcast:0.0.0.0  Mask:255.255.0.0  
          UP BROADCAST MULTICAST  MTU:1500  Metric:1  
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0  
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0  
          collisions:0 txqueuelen:0  
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)  
  
Also dont forget to specify the path mappings between projects path at the developers host and projects path at the container docker-compose.yml file.  
  
**2.4 -**And launch this configuration for example via Debug button, right from Run one in PyCharm.  
**2.5 -**Create a python script which would launch your project and add the following code for debug initialization as first lines of this script.  
(Make sure that python-debugg-p3k.egg is in $PYTHONPATH, or this code couldnt import pydevd. thus reason why you guys cant trigger the Debug using remote interpreter with DOCKER in PyCharm ^_^ ...)  

import pydevd  
pydevd.settrace('172.17.42.1',  
suspend=False, port=8765,  
stdoutToServer=True, stderrToServer=True)  
  
**2.6 -** Finally, you will be able to set breakpoints and llaunch your application from the hoist, in the container via the created script. For example:  
  
docker-compose run '66d888437187' python 'script_name' 'args'  

On start, your launching script will connect to python debug server, which is running on the developers host, and stop on breakpoints set. Debugger features will be available as usual...  
  
Outcome result is as follows:  
  
[![pycharm remote interpreter with docker debuging .jpg](https://s18.postimg.org/izp8vg7vt/pycharm_remote_interpreter_with_docker_debuging.jpg)](https://postimg.org/image/pdebypcrp/)

Tomorrow will do the Solution #2 (H4rdC0r3) on how to do the same but reinventing the wheel and bypassing all this shit by using a reversed ssh tunnel to reach same end.    
  
Cheers  
  
Miguel  
Mail - stryng@gmail.com / mtavares@itgatedev.com   
Skype - miguel.tavares  
