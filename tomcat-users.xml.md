## tomcat-users.xml

https://examples.javacodegeeks.com/enterprise-java/tomcat/tomcat-users-xml-configuration-example/


База данных пользователей **Tomcat** по умолчанию.  
Описана база данных как realm по умолчанию.  
Дефолтовый Realm указывает на использование базы пользователей в файле tomcat-users.xml  

Список имен ролей, узывается внутри каждого из приложений:  
для **/webapps/manager** в его собственном **web.xml**  
### Роли:
* manager-gui
* manager-script
* manager-jmx
* manager-status
  


