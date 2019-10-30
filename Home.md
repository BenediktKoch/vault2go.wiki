# Welcome to the vault2go wiki!

The mission of this project: make the vault process simple

To encrypt cleartext passwords, you have to use multiple tools (vault, keytool) 

and perform multiple [steps](https://access.redhat.com/documentation/enus/jboss_enterprise_application_platform/6.1/html/security_guide/create_a_java_keystore_to_store_sensitive_strings). 

That's why in every company, there are cleartext passwords in jboss configuration file e.g. standalone.xml.

vault2go.sh automates the process and generates a standalone.xml with encryped passwords.

