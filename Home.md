Welcome to the com.castsoftware.labs.oraclePostgreSQLmigration wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***
# Introduction
This extension adds support for **Oracle** .sql , *.java , *.properties file, shell and perl scripts.
It manages the following aspects:
* Create property for the code line to address the modified specification of ORACLE to PostgreSQL 
* Application reference pattern  ***.sql** ,***.java** , ***.properties**, shell and perl files
* Reference pattern  pre-defined in  xml config  file  of the extension. 

Support for ORACLE ..**.sql files
Reference pattern pre-defined in  XML config file Search tag of the extension. 

Support for ..**.java files
Reference pattern pre-defined in  XML config file javafileSearch tag of the extension. 
 
Support for ..**.properties, shell and perl files
Reference pattern pre-defined in xml config file propertiesfileSearch tag of the extension. 
  > Define the following in config 
* 	RegexPattern (Default)
* 	propertyname (pre-defined in the extension) 
* 	Rulename(pre-defined in the extension) 

It manages the following aspects:
* Create a property for following ORACLE Ref in SQL code to help PostgreSQL code specification:
  - Modified Built-In functions between ORACLE & PostgreSQL
  - Modified Data Types  between ORACLE & PostgreSQL
    Modified language expressions between ORACLE & PostgreSQL
   

  
# In what situation should you install this extension?
This extension is a client-specific User community extension,  When your application needs ORACLE to PostgreSQL migration and has **.SQL** file especially need to capture a list of code lines that need to be refactored during migration progress and sizing.

## Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of code Migration bookmark Rules category exists and needs manual attention.

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)| 


# ORACLE  versions compatibility

This extension is compatible with the following versions :

|  version   | Supported | Comment |
| -----------------------------|:---------:|:--------|
| Oracle 19c, 18c, 12c, 11g, 10g and 9i      |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| PostgreSQL 14.x, 13.x, 12.x, 11.x, 10.x and 9.x     |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |

# CAST AIP compatibility

This extension is compatible with all AIP versions from 8.3.3 + and will be also in future versions.
It relies on Extension SDK API, and comes with its own AIP upgrade (backward compatible)

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

This extension is compatible with the following DBMS servers (hosting the Analysis Service):


| CAST AIP release       | CSS3 | CSS4 | PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


# Configuration instructions

Once registered (Manage Extension with Server Manager), this extension process .SQL ORACLEPostgreSQL migration after analysis in Application unit.
![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.ORACLEoraclemigration/master/ibmdb.png)

* Save settings


# Operation instructions

## Source preparation and analysis configuration instructions
Extension  will work  at application level (after all analyzers)
Check that there are no errors/warnings in the applicationextensions*.log file.

 
## Analysis Dependency 
    
    product SQL Analyzer >= 2.1.0
   

* Check Application Unit content
   ![](https://github.com/CAST-Extend/com.castsoftware.labs.ORACLEPostgreSQLmigration/blob/master/log.png)
  * properties created will be reported in the log. The content will also reflect this.
    

# What results can you expect?
Support for PostgreSQL ORACLE migration and code reference line
![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.oraclePostgreSQLmigration/main/Dashboard.JPG)

## List of custom objects: 
None
## List of links between custom objects:
None
## Sample graphical view in Enlighten:
![](https://github.com/CAST-Extend/com.castsoftware.labs.DB2PostgreSQLmigration/blob/master/fetchCapture.PNG)

## List of quality rules 
*  Built-in SQL Functions need to be refactored.
*  Converting SQL language elements variations from ORACLE to PostgreSQL.
*  Datetime interval expressions need to be refactored.
*  Data Types variations  from ORACLE to PostgreSQL.
*  SELECT Statements from ORACLE to PostgreSQL need to be refactored.
*  CREATE TABLE statement from ORACLE to PostgreSQL need to be refactored


# Known issues

- Extension doesnot support of Oracle DB files delivered as UAX source files.


# Limitations and potential enhancements
Dependency : SQL Analyzer, & JEE Analyzer and AIP 8.3.3
Limitation : ORACLEPostgreSQLmigration will scan ORACLE *.sql ,*.java , *.properties file only as per parse definition Xml file.


# Versions

## Version 1.0.0 Release Notes
Initial Version created by Labs community

## Version 1.0.1 Release Notes
Fixed issue with Reference Finder.