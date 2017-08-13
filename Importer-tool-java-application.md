# Importer tool

Introduction:

The main purpose of the tool is to parse provided xml file and insert the all extracted information into a database
# Java application

Import tool is java based application. It is an executable jar file. To start it from the command line the following command should be executed:

java -jar ImporterTool-0.0.1-SNAPSHOT-shaded.jar arg1

Where arg1 is the full path to the xml file. 

### Basic steps

1.	Get xml from the specific directory.
2.	Parse provided xml file into java objects. The java objects are auto generated during the maven generate source phase. All generated java object are based on the provided xsd schemes.
3.	Record the all extracted information into database. 

For more detail information please see the workflow diagram bellow:
![](https://github.com/pmeshkova/documents/blob/master/BasicFlow.PNG)

### Basic steps
1.	Add archive meta data
2.	Add associated with archive archive del information 
3.	Add associated with archive del information (folder and register)
4.	Add associated with map folder information (subfolder or register)
5.	Add associated register information (document)
6.	Add document 

For more detailed information see the diagram bellow:
![](https://github.com/pmeshkova/documents/blob/master/AddDataFlow.PNG)