### GMaven project settings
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



