# 1. Apache Tomcat
Apache Tomcat is a web container which allows to run servlet and JavaServer Pages (JSP) based web applications. Most of the modern Java web frameworks are based on servlets, e.g. JavaServer Faces, Struts, Spring.

Apache Tomcat also provides by default a HTTP connector on port 8080, i.e., Tomcat can also be used as HTTP server. But the performance of Tomcat is not as good as the performance of a designated web server, like the Apache HTTP server.

# 2. Installation

##2.0 MAC
1.Download a binary distribution of the core module: apache-tomcat-8.0.30.tar.gz from [link](http://tomcat.apache.org/download-80.cgi). I picked the tar.gz in Binary Distributions / Core section.

 
2.Opening/unarchiving the archive will create a folder structure in your Downloads folder: (btw, this free Unarchiver app is perfect for all kinds of compressed files and superior to the built-in Archive Utility.app)
~/Downloads/apache-tomcat-8.0.30

 
3.Open to Terminal app to move the unarchived distribution to /usr/local
```javascript
sudo mkdir -p /usr/local
sudo mv ~/Downloads/apache-tomcat-8.0.30 /usr/local
```


4.To make it easy to replace this release with future releases, we are going to create a symbolic link that we are going to use when referring to Tomcat (after removing the old link, you might have from installing a previous version):

```javascript
sudo rm -f /Library/Tomcat
sudo ln -s /usr/local/apache-tomcat-8.0.30 /Library/Tomcat
```

5.Change ownership of the /Library/Tomcat folder hierarchy:
```javascript
sudo chown -R <your_username> /Library/Tomcat
```
6.Make all scripts executable:
```javascript
sudo chmod +x /Library/Tomcat/bin/*.sh
```
![](https://wolfpaulus.com/wp-content/uploads/2015/09/tc8030.png)
 

##2.1. Ubuntu Linux

For Ubuntu you can install Tomcat via the following commands.

```javascript

sudo apt-get install tomcat7

 
sudo apt-get install tomcat7-admin

 
sudo apt-get install tomcat7-docs

 
sudo apt-get install tomcat7-examples 
 
```
 
##2.2. Windows

Download the Windows installer for Tomcat7 from the Apache Tomcat Homepage and run the installer.

#3. Managing Apache Tomcat
##3.1. Start Tomcat on Ubuntu (Linux)

In Ubuntu the Tomcat server is started automatically. To restart Tomcat use the following command.

```javascript
# Restart
sudo /etc/init.d/tomcat7 restart

# Stop 
sudo /etc/init.d/tomcat7 stop 
```
##3.2. Start Tomcat on Windows

To start Tomcat use tomcat7.exe in the bin directory.

##3.3. Test Tomcat

The default port for Tomcat is 8080. After starting Tomcat on your local machine, you can validate if Tomcat is running the URL: http://localhost:8080

This should show a web page similar to the following.
![](http://www.vogella.com/tutorials/ApacheTomcat/images/xtomcat_initialpage10.png.pagespeed.ic.RhXBZ1ovUu.png)  

##3.4. Admin console

Tomcat provides a webbased adminstration console which can be started via the following link: http://localhost:8080/manager/html

The available users can be found in the tomcat-users.xml file of the Tomcat configuration directory, i.e., the /etc/tomcat/tomcat-users.xml file under Ubuntu.

On Ubuntu the user for the administrator console is not created automatically, you have to add the user entry manually to the /etc/tomcat7/tomcat-users.xml . The following listing gives an example for a user. To get more information try to login and see the resulting error message. Once you entered a user and a password, restart the Tomcat server to ensure your new users is activated.

<role rolename="manager-gui" />
<user username="tomcat" password="s3cret" roles="manager-gui" /> 
The default user for the Tomcat administration console under Windows is admin with the admin password.

##3.5. Deployment

The standard deployment format for webapplications is a .war file. If you create a war application just put this application into the webapps folder. The next time tomcat starts it will unpack the war and make the application available.

Web applications may require external libraries. Typically, web application contain their own libraries but if you want to make certain libraries available for all applications you can put them into the folder "lib" and a subfolder below "lib". These libraries are then available for all web applications.

#4. Developing Java web applications

After going through the setup you probably want to learn how to develop servlets and JSP on installation directory. Please see Servlets and JSP development - Tutorial

#5. Tomcat as HTTP Server

contains also a HTTP connector which can be used to serve static HTML pages. The standard directory which will be served is below the Tomcat webapps/ROOT below the installation directory. Place static content into this directory.

To allow directory browsing via Apache Tomcat change the listings parameter in the file conf/web.xml from false to true.
```javascript
<servlet>
        <servlet-name>default</servlet-name>
        <servlet-class>org.apache.catalina.servlets.DefaultServlet</servlet-class>
        <init-param>
            <param-name>debug</param-name>
            <param-value>0</param-value>
        </init-param>
        <init-param>
            <param-name>listings</param-name>
            <param-value>true</param-value>
        </init-param>
        <load-on-startup>1</load-on-startup>
    </servlet> 

```

#6. Eclipse integration
[link](http://stackoverflow.com/questions/17868232/how-to-use-tomcat-8-in-eclipse)


 change directory to tomcat directory to solve 404 error. Also add WTP plugins.

#7 First Program on apache tomcat
[tutorial](http://www.tutorialspoint.com/articles/run-your-first-jsp-program-in-apache-tomcat-server)


 [examples] (http://localhost:8080/examples/servlets/)