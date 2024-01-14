### Reload GMaven project with plugins  
GMaven by default not resolve plugins when importing project. Because it takes extra time and, as a rule, the plugins are already exists in the local repository or they are resolved when executing tasks. But if you need to resolved plugins manually so that they also appear in the GMaven build tool window, then there is a special action. (additional task - dependency:resolve-plugins)  
Right click on project or module node -> Reload GMaven Project With Plugins  
![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/767b070a-3ff6-438c-8f27-eac2484a90f9)


### Reset profile state to default  
Reset profile state to default as when opening the project for the first time.
Right click on project or profile node -> Reset Profile State To Default  
![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/934a20be-e9b2-4b99-b807-9c0bb46d4e7b)


### GMaven ignore project  
Ignore a project with its sub-projects. Default platform action in GMaven build tool window ignore only current project without its sub-projects(if it exists).  
Right click on project build file(usually pom.xml) -> GMaven: Ignore Project  
![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/7efd714a-3089-440a-bbc4-f766f7241247)


### GMaven show effective pom
Execute task: help:effective-pom for single build file(-N flag)    
Right click on project build file(usually pom.xml) -> GMaven: Show Effective POM
![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/36ddc0c4-3e93-4c76-b91f-cc3ff660968a)

