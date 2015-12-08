Drools Workbench(drools-wb)
==================

### What is Drools Workbench?
   Drools Workbench is a web application that provides a generic web ui for authoring and management of rules. This can also be used for testing and deploying the rules. Previously it was named under Guvnor. From drools version 6.0, it has been rewritten using [uberfire framework](http://uberfireframework.org), a Rich Client Platform framework ready for the Web build on top of [GWT](https://en.wikipedia.org/wiki/Google_Web_Toolkit) and [Errai](http://erraiframework.org/).  Don't be confused with following terminologies: **drools wb, guvnor, jBPM-wb, kie-wb**. Diagram below should help:

![kie wb system diagram](http://3.bp.blogspot.com/-9IYSRxKElUg/UcmSROjYkQI/AAAAAAAABfE/Mp2iI64eu2Q/s640/kie-structure.png)

And don't forget to checkout this [awesome blog](http://blog.athico.com/2013/06/goodbye-guvnor-hello-drools-workbench.html) posted by **Michael Anstis** that should clear all confusions. 

### When to use drools-wb?
   If you are looking for the web application to author, test and deploy the rules, drools-wb is the generic web app ready to be used. Here is the [link](http://www.drools.org/download/download.html) to download drools-wb.

### How to setup drools-wb?
   I am going to explain how you can startup drools-wb on Apache Tomcat. Version 6.3 has been tested on tomcat 7 and java 7.
- Make sure you have [Java](http://www.oracle.com/technetwork/java/javase/downloads/index.html) installed and environment variables setup(JAVA_HOME and path). You just need java jre but I am ok with JDK too. 
- Download [Apache Tomcat 7](http://tomcat.apache.org/download-70.cgi) if you don't have yet. Please select correct distro and install as service or just host using zip/archived based on your preference. Please check [Apache-Tomcat-guide](http://github.com/bhochhi/Apache-Tomcat-guide/wiki) if you need any help. (Windows users!! Make sure you install tomcat into root directory so that you don't run path length issue when copying drools-wb)
- From above link click 'Tomcat 7+ WAR' to download the war file. Or click [here](http://download.jboss.org/drools/release/6.3.0.Final/kie-drools-wb-6.3.0.Final-tomcat7.war) to download drools-wb version 6.3.0 final directly.
- Extract the downloaded war file into a folder name you want be to your context. let's say 'drools-wb'. You can extract the war using "jar -xvf drools-wb.war" command. Or easiest way to extract in windows is, change the extension to .zip and use zip tool to extract to folder "drools-wb".
- Next, open up the Readme.txt file and follow all those instructions. Or just complete following steps( I recommend clone my [repo](https://github.com/bhochhi/drools-guide)):
 * Copy all jars from [drools-guide](https://github.com/bhochhi/drools-guide/tree/master/btm-dependencies) into your TOMCAT_HOME/lib
 * Copy btm-config.properties from  https://github.com/bhochhi/drools-guide/tree/master//btm-config.properties into your TOMCAT_HOME/conf
 * Copy resources.properties from https://github.com/bhochhi/drools-guide/tree/master//resources.properties into your TOMCAT_HOME/conf
 * Copy [setenv.sh](https://github.com/bhochhi/drools-guide/tree/master/setenv.sh) or [setenv.bat](https://github.com/bhochhi/drools-guide/tree/master/setenv.bat) file inside TOMCAT_HOME/bin
 *   

 



4. Where are resources if help needed?

5. What is an architecture of Drools Workbench?

6. why use Drools workbench?




Troubleshooting
--
**If you encounter following exceptions:**
```java
java.lang.ClassNotFoundException: bitronix.tm.integration.tomcat55.BTMLifecycleListener
```
==> This normally happens when you miss to include the dependencies mentions above at how to setup drools.

```
javax.persistence.PersistenceException: [PersistenceUnit: org.jbpm.domain] Unable to build EntityManagerFactory
```
references:
- [drools-wb docs]: http://docs.jboss.org/drools/release/6.3.0.Final/drools-docs/html/pt05.html