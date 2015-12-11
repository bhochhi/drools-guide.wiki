As you can see this is two steps process, first authentication and then authorization. Drools workbench, does really good job: deferring the authentication mechanism upto the containers. So, you want to use LDAP with Drools wb, you need to look for how to use LDAP with your container you intend you use, for instance Tomcat. Then you have authorization step, where your app decides which resources should be available to which type of roles that user claims to be. Please check my [other doc]() to know more on how you use LDAP in your Tomcat app. 

Once your LDAP is working.   

https://groups.google.com/forum/#!msg/drools-setup/1UMQuG4UwmA/WEx16WXICAAJ
https://www-01.ibm.com/support/knowledgecenter/SSZH4A_6.0.0/com.ibm.worklight.help.doc/appcenter/r_ac_tom_ldap.html
http://ldapwiki.willeke.com/wiki/Tomcat%20And%20LDAP
