Installation manual for project fearsREST:

System requirements:
- have Apache Tomcat server in your computer
- have access to the internet

Link to Github project:
- https://github.com/Pacek99/faersREST

Comment:
To run this part of the project u firstly need to have already 
created database via an import project from colleague G. Mohňanský, 
link to his project: https://github.com/mohnanskygabriel/faersDb

Steps:

1.Download and Build this Maven project.

2.In the target folder, find the faersREST.war file and copy it into webapps
  folder in your Apache Tomcat server directory.

3.Open the command line in the <Tomcat Root>/bin directory of your Apache Tomcat server.

4.Start Apache Tomcat via Command Line. E.g. in Windows with command:
  catalina.bat start  

After executing all steps, the app should run and work in the browser.
You can verify the functionality of REST service requests via Postman.

Syntax of requests:
- to find brand name by part of the name of the drug: 
  http://localhost:8080/faersREST/webapi/brandnames/DRUG_NAME
- to find brand name by part of the name of active substance name of the drug: 
  http://localhost:8080/faersREST/webapi/substancename/SUBSTANCE_NAME
- to find brand name by part of the manufacturer name of the drug: 
  http://localhost:8080/faersREST/webapi/manufacturername/MANUFACTURER_NAME
- to find side effects of the specific drug by it's brand name: 
  http://localhost:8080/faersREST/webapi/sideeffects/BRAND_NAME