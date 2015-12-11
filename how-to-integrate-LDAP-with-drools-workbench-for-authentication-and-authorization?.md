As you can see this is two steps process, first authentication and then authorization. Drools workbench, does really good job: deferring the authentication mechanism up to the containers. So, you want to use LDAP with Drools wb, you need to look for how to integrate LDAP with your container that you intend you use, for instance Tomcat. Please check my [other doc]() to know more on how to integrate LDAP in your Tomcat server. 

Once your LDAP is setup on Tomcat server, You can verify by login into drools-wb, it should let you login but will not show any resources because we still have second to part to complete: Authorization. As explained before, authorization should be handle by the application, where your application decides which resources should be available to which type of roles that user claims to be. The roles means the group names which the user has been assigned in your LDAP directory. For drools-wb application follow the following steps. 

1. 

https://groups.google.com/forum/#!msg/drools-setup/1UMQuG4UwmA/WEx16WXICAAJ
https://www-01.ibm.com/support/knowledgecenter/SSZH4A_6.0.0/com.ibm.worklight.help.doc/appcenter/r_ac_tom_ldap.html
http://ldapwiki.willeke.com/wiki/Tomcat%20And%20LDAP
