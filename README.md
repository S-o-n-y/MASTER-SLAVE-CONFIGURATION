TABLE OF CONTENTS

1.	Create one master and five slave nodes and install nginx (Slave-1), httpd (Slave-2), SonarQube (Slave-3), tomcat (Slave-4) and deploy any one Static application in any one of the web servers (httpd & nginx) (Slave-5).
2.	Create one master and five slave nodes and deploy python web applications through manually (Slave-1), bash script (Slave-2), terraform (Slave-3) and deploy java-based application through manually (Slave-4) and bash script (Slave-5).
# MASTER-SLAVE-CONFIGURATION









3.	Create one master and five slave nodes and install nginx (Slave-1), httpd (Slave-2), SonarQube (Slave-3), tomcat (Slave-4) and deploy any one Static application in any one of the web servers (httpd & nginx) (Slave-5).
•	Create two EC2 instance for master and slave.
 
•	Install java-openjdk11 in both master and slaves. Install Jenkins. Start and enable the Jenkins in master.
 

•	Jenkins is hosted successfully with the port of 8080.
 
•	Created one node i.e, slave-1
 

•	Add any description and number of executors.
 
•	Add Remote root directory i.e., (/home/ec2-user), labels, in launch method (launch agents via SSH) add host as (private ip address).
 

•	Select ssh username and enter key as .pem. Add credentials and host key.
 
Slave-1: In slave 1 add created node in label.
 

•	In execute shell add httpd install and start and enable install.
 
•	Successfully hosted httpd.
 


Slave-2: In slave-2 add created node in label.
 
•	In execute shell install nginx and start and enable nginx.
 


•	Successfully hosted nginx.
 
Slave-3: In slave-3 add created node in label.
 

•	In execute shell add SonarQube download link and provided permissions  and finally started the SonarQube.
 
•	Successfully hosted SonarQube.
 

Slave-4: In Slave-4 add created node in label.
 
•	In execute shell added install java and downloaded tomcat, extract it and finally started the tomcat.
 
•	Successfully hosted tomcat.
 
Slave-5:  In slave-5 added created node in label.
 

•	Install git and java-openjdk11 in slave instances. Added ecomm URL in git.
 
•	In execute shell install httpd and start and enable the httpd and copy that into httpd document root directory i.e., /var/www/html/.
 

•	Successfully hosted static application i.e., ecomm.
 
















Method-2
2.	Create one master and five slave nodes and deploy python web applications through manually (Slave-1), bash script (Slave-2), terraform (Slave-3) and deploy java-based application through manually (Slave-4) and bash script (Slave-5).
Slave-1: Created two ec2 instances for both master and slave. Install git and java-openjdk11 in both instances.
 
 

Slave-1: Manually clone the flask-library-app repo URL. Here can see got flask directory, go inside that directory we can see some files. Check the port in app.py.
•	Run pip3 install -r requirements.txt
•	Also run screen -m -d python3 app.py
 
 

•	Successfully hosted flask-library-app.
 
Slave-2: Created node. In Slave-2 added created node in label.
 

•	Added flask-library-app repo Url in git.
 
•	In execute shell installed python 3 and added some commands.
 

•	Successfully hosted flask-library-app.
 
Slave-3: In slave-3 added created node in label.
 

•	Added terraform script Url repo in git.
 
•	In execute shell install terraform and add commands as init and apply.
 

•	Here we can see the created instances with terraform script.
 
•	With the newly created instance ip successfully hosted flask-app-library app.
 

Slave-4: Java application:
•	Install git 
 
•	Clone the Java calculator repo URL. Install java-1.8*.
 

•	Go inside that Java Calculator. Install maven.
 
•	Run mvn test.
 

•	Run mvn package.
 
 

•	Again clone the Java web calculator repo URL. Run mvn test and mvn package.
 
 

•	After getting webapp-0.1.war file. Install httpd, start and enable the httpd.
 
•	Send webapp-0.1.war in document root directory.
 

•	Download apache tomcat and unzip it.
 
•	Start the tomcat.
•	From the above terminal got inside the host-manager and manager and comment out near value.
 


•	Successfully hosted java web calculator with tomcat.
 
•	Push the below files in git hub.
 
 
 


•	From below fig we can see the pushed files in github.
 
Slave-5: In slave-5 added created node in label.
 


•	Clone the UrL in git.
 
•	In execute shell add the below commands and start the tomcat.
 

•	Tomcat is created and added webapp file.
 
•	Successfully created java web calculator.
 



