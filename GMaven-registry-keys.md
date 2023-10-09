### GMaven registry keys
For go to registry keys press the shift key twice and input - Registry. And start input gmaven.  
![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/c2ff5b8d-a444-4244-a590-9114b642b92d)

### gmaven.lifecycles
Specifies a set of Maven tasks to display in GMaven tool window (comma delimiter).  
Default values: 'clean,validate,compile,test,package,verify,install,deploy,site'.   
![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/cbdc686f-4e13-48bb-8cd9-39197ec47a8a)  
The value may contain spaces, for example: clean package,test,install   
Then, with one click, several tasks will be completed at once. 
In this example GMaven tool window will contain three lifecycle nodes: 'clean package','test','install'.  
And click on node - 'clean package' performs two tasks at once clean and package.   
![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/ce8203ec-201a-4994-b445-76aae5b174de)   
Need re-import. 

### gmaven.bundled.wrapper.version
The default version of maven that will be downloaded (https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven) and used as default if no others are found.

### gmaven.import.library.sync.sources
Sync *-source.jar file on project import for added it to dependency as source. Disabled by default for best performance.

### gmaven.mvnd.path
Maven daemon terminal command: - mvnd by default.

### gmaven.server.debug
For remote debug maven process. (Only for development).

### GMAVEN.system.in.process
Do not change! This the system variable IDEA External System.


  



