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

1.Download this Maven project.

2.In project directory find file DaoFactory.java, open it and in methods:
 - getPostgresBrandNameDao()
 - getPostgresSubstanceNameDao()
 - getPostgresManufacturerNameDao()
 - getPostgresSideEffectsDao()

rewrite command "dataSource.setPassword("0000");" by changing parameter 0000 to your personal password to database.

3.Open the command line in the project directory and use command: mvn package

4.In the target folder, find the faersREST.war file and move it into webapps
  folder in your Apache Tomcat server directory.

5.Open the command line in the <Tomcat Root>/bin directory of your Apache Tomcat server.

6.Start Apache Tomcat via Command Line. E.g. in Windows with command:
  catalina.bat start  

After executing all steps we can verify if the app is working by entering "localhost:8080/faersREST/" to browser. 
It should display page with information text "Application faersREST is working!". 

You can verify the functionality of REST service requests via Postman or normally in browser.

Syntax of requests:
- to find brand name by part of the name of the drug: 
  http://localhost:8080/faersREST/webapi/brandnames/DRUG_NAME
- to find brand name by part of the name of active substance name of the drug: 
  http://localhost:8080/faersREST/webapi/substancename/SUBSTANCE_NAME
- to find brand name by part of the manufacturer name of the drug: 
  http://localhost:8080/faersREST/webapi/manufacturername/MANUFACTURER_NAME
- to find side effects of the specific drug by it's brand name: 
  http://localhost:8080/faersREST/webapi/sideeffects/BRAND_NAME