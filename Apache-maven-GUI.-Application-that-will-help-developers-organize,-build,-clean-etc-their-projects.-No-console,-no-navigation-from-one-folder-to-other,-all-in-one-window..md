=Apache MAVEN GUI application=

===Application:===
http://i58.tinypic.com/6xxi1c.png

===Application in work:===
http://i61.tinypic.com/18ccpg.png

===Application UI in "Create new project" tab:===
http://i60.tinypic.com/29a1oy.png
==Introduction:==

Apache maven GUI. Application that will help developers organize, build, clean etc. their projects. Without console, without navigation from one folder to other, just all in one window.

Hello guys, today 01-09-2014 and first version of  project is ready. I have committed last changes and wrote short help that you can find here and in application "Help" tab.

This project created for my requirements but also I think that it can help for other developer. So , please try it and if you find this project interesting but you think that some other features need to be implemented please contact with me and I will try to implement all best features in next version.

==Help==

===Tab 1 :===
In the left side you can see projects list table where you can add new project or remove old project. 
Also there you can see project status:

||Blue point || Project available and ready||
||Yellow point || Project available but busy (some command still executing)||
||Gray point || Project unavailable (removed or not contain MAVEN pom.xml file)||
||Red point || Some command crashed in this project||

When you click in some project name you will see work panel where you can:

  * Open project folder (click on icon near project name)
  * Run some default MAVEN command in project folder
  * Run custom MAVEN command in project folder
	
===TAB 2 :===
In this tab you can setup and generate new MAVEN project. Just select folder which will save new project and fill project name and package path fields. Also select on of default MAVEN archetype or select "custom" and fill your archetype.
	
===TAB 3 :===
Here you need setup MAVEN home folder. Just download MAVEN and extract into some folder, then select MAVEN folder and press "Save".

==Features==

MAVEN Project creation, MAVEN commands executing in project folder, Open project folder from application.

== Fixed ==

== Improved==