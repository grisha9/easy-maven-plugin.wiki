### Reload GMaven project with plugins  
GMaven by default not resolve plugins when importing project. Because it takes extra time and, as a rule, the plugins are already exists in the local repository or they are resolved when executing tasks. But if you need to resolved plugins manually so that they also appear in the GMaven build tool window, then there is a special action. (additional task - dependency:resolve-plugins)  
Right click on project or module node -> Reload GMaven Project With Plugins  
![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/767b070a-3ff6-438c-8f27-eac2484a90f9)


### Download all sources
Right click on project node -> Reload GMaven Project With Sources. All '*-sources.jar' for dependencies will be downloaded and the project will be reloaded.
This action automatically enable setting - [check sources](https://github.com/grisha9/gmaven-plugin/wiki/GMaven-project-settings#check-sources) for adding sources.jar to IDEA project structure.   
![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/6de0b767-e83a-49ed-be78-d8215a40571b)  


### Reset profile state to default  
Reset profile state to default as when opening the project for the first time.
Right click on project or profile node -> Reset Profile State To Default  
![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/934a20be-e9b2-4b99-b807-9c0bb46d4e7b)


### Show all phases
Show all maven phases with ability grouping it by lifecycle. For grouping: GMaven tool window -> options -> Group Tasks.  
Right click on project node -> Show All Phases  
![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/e2b0425d-b062-40ca-b4a1-d7daedfcf6de) 
![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/bf0c98bb-7125-4ea6-b9fb-98a269e61567)
   

### Ignore project  
Ignore a project with its sub-projects. Default platform action in GMaven build tool window ignore only current project without its sub-projects(if it exists).  
Right click on project build file(usually pom.xml) -> GMaven: Ignore Project  
![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/7efd714a-3089-440a-bbc4-f766f7241247)


### Show effective pom
Execute task: help:effective-pom for single build file(-N flag)    
Right click on project build file(usually pom.xml) -> GMaven: Show Effective POM
![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/36ddc0c4-3e93-4c76-b91f-cc3ff660968a)


### Search by artifactId from dependencyManagement and pluginManagement sections
Opening search dialog for selected artifactId after click on search icon.  
(Bundled maven plugin should be disabled that feature not intersected)   
![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/009f432b-5b47-4488-af59-c9a84b7773c1)
![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/7ecec088-9f87-484d-910d-125a4032314c)   


### Link/Unlink Maven or Easy-Maven   

https://github.com/user-attachments/assets/a1dd3abf-627e-4b03-a9ae-155ce184048f     






