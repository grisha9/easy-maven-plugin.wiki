### Easy Maven project settings
![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/0b4b0b21-e0f0-49b2-92e0-ac9e775a4ce1)

### Non-recursive
Added -N Maven options. Do not recurse into sub-projects

### Use whole project context for task execution
Also build projects that required by task execution.  
For example, we have a parent project: 'parent-project' and two of its modules - 'core' and 'web'.  
And 'web' module requires 'core' module to assembly.  
If run task 'compile' for 'web' module there will be an error - 'Could not resolve dependencies - core.jar' (In bundled Maven-plugin).  
This option resolve with problem. And running a task to compile for 'web' module will compile modules 'core' and 'web'.   
But it takes a little extra time to computation. 

### Create separate modules for production and test roots
Creates separate modules in IDEA for src/main and for src/test.   
Can be useful when tests use a different version of the JDK.

### Delegate tasks execution to Maven Daemon
Performs tasks in IDEA terminal use mvnd command.  
For example if we run clean on project then will execute 'mvnd clean' instead 'mvn clean'.   
Mvnd must be installed and Terminal and Shell Script plugins should be enabled!     
[https://github.com/apache/maven-mvnd/#readme](https://github.com/apache/maven-mvnd/#readme)

### Show plugin nodes in Build tool window
This option hides or shows plugin nodes in the GMaven tool window. 
It can be useful in large projects to have fewer elements in the tree and render it faster.

### Update Snapshot mode
Snapshot mode settings are placed on the GMaven-tool panel for quick access
![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/e610a958-d079-4225-aa5b-ad28c66317a8)

It has three modes:

![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/5b113773-67e4-406d-b9e4-ceadf4a02292)
Default mode. No additional args in command line.

![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/65129d91-27a3-4020-9422-56f5aa736fdd)
Suppress SNAPSHOT updates. Added -nsu arg to command line. For best performance. No network query to check new snapshot version.

![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/d466613a-cb60-428a-80b7-b38e0901e080)
Forces a check for missing releases and updated snapshots on remote repositories. Added -U arg to command line.


### Check sources
Checking sources files in local repository when the project is reloading. Additional operation to check a file '-sources.jar' on disk. May take a little extra time. If setting enabled and sources file exists then will be added to IDEA project structure as path of sources for dependency. Automatically enabled when the action starts - [downloading all sources](https://github.com/grisha9/gmaven-plugin/wiki/Actions#download-all-sources) 
![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/dc3f07ed-e14f-48dc-8392-ed51d67bec9b)


### Readonly mode
Often you just need to open a project without loading dependencies. This mode allows you to do this. It can also be enabled in the tool window. In this mode, all modules and source roots are recognized and, therefore, navigation through project classes works correctly.As a result, you can work with the project more comfortable than in trust mode and not fill your disk with unnecessary dependencies.   
![image](https://github.com/user-attachments/assets/27571324-8198-49e7-ba72-cc88c8cd91a9)   


### Maven Daemon full support
You can select maven daemon as maven home. As a result, project synchronization and other maven tasks will be executed through mvnd. This can improve the performance of maven tasks. You will also need to specify the full path to the mvnd distribution. For example set path: "/home/Grigoriy.Myasoedov/.sdkman/candidates/mvnd/1.0.2" as in screenshot. This path should contain bin sub-folder with mwnd execution files.   
![image](https://github.com/user-attachments/assets/4aa9a044-053e-46e6-b189-175d6150c3c5)  

### WSL Support (Wondows users only)   
![image](https://github.com/user-attachments/assets/1af895a2-8e07-421a-82bc-9af8d17f2797)   

Use WSL path for project - run Maven tasks on Linux. Otherwise, if disabled then Maven will be running on Windows with paths like : '\\wsl$\Ubuntu\home\user\project'. 

### Additional import Maven args.  
<img width="786" height="140" alt="image" src="https://github.com/user-attachments/assets/8404df98-4e2c-46dc-896b-cde45cdcd7f3" />   

Allows you to set additional Maven parameters for import.  













