# Welcome to the vault2go

The mission of this project: make the jboss vault process simple

To encrypt cleartext passwords, you have to use multiple tools (vault, keytool) 

and perform multiple [steps](https://access.redhat.com/documentation/en-us/jboss_enterprise_application_platform/6.1/html/security_guide/create_a_java_keystore_to_store_sensitive_strings). 

With vault2go.sh, a standalone.xml with encrypted passwords is ready-to-go in less than one minute with the following commands:

1. `vault2go.sh  /home/myuser/jboss   oracle_pw   Tz5ok2p`
2. `cp VAULT.standalone.xml standalone.xml`


### Encryption 
In the following example, we need to encrypt the oracle database password.

`vault2go.sh  /home/myuser/jboss   oracle_pw   Tz5ok2p`

1. parameter is the JBOSS_HOME directory
2. parameter is an alias to identify the password
3. parameter is the cleartext password

That's all. Encryption is done.

### Activate new standalone.xml
The password for the oracle database user is now encrypted. 
In JBoss configuration directory you will find 3 new files:

1. VAULT.standalone.xml
2. VAULT.keystore
3. VAULT.dat

All you have to do: `cp VAULT.standalone.xml standalone.xml`

### Check encryption in case of trouble
Check encrytion with this command:

`vault2go.sh /home/myuser/jboss  oracle_pw`

The output should be something like `Tz5ok2p` :-)