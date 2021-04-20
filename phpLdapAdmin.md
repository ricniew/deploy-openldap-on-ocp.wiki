

## 1. General

Documentation can be found here:  [Main Page phpLDAPadmin](http://phpldapadmin.sourceforge.net/wiki/index.php/Main_Page)

This phpLdapAdmin tool is installed by default and can be accessed by the URL returned in the following command:

    # oc get routes openldapadmin -n  openldap
    NAME            HOST/PORT                                            PATH   SERVICES        PORT    TERMINATION   WILDCARD
    openldapadmin   openldapadmin-openldap.apps.xxxxxxx.ibm.com          openldapadmin   https   passthrough   None
    #

Hence, based on the defaults used during OpenLDAP and phpLDAPAdmin deployment: 
   
 > The phpLDAPAdmin URL: **https://openldapadmin-openldap.apps.xxxxxxx.ibm.com** \
 > OPENLDAP Base DN: **dc=example,dc=com** \
 > OPENLDAP login DN: **cn=admin,dc=example,dc=com** \
 > OPENLDAP login password: **passw0rd** 

## 2. Login

<img src="https://github.com/ricniew/deploy-openldap-on-ocp/blob/master/openldap/images/phpLDAPAdmin-url.png" width="70%"  />

<img src="https://github.com/ricniew/deploy-openldap-on-ocp/blob/master/openldap/images/phpLDAPAdmin-login.png" width="70%"  />

If you did import the [samle LDIFF file](/https://github.om/ricniew/deploy-openldap-on-ocp/wiki/sample-ldif), either using the phpLDAPadmin tool or using `ldapadd `command you will see the following groups and users based on the Opendldap deployment defaults:

<img src="https://github.com/ricniew/deploy-openldap-on-ocp/blob/master/openldap/images/phpLDAPAdmin-after-login.png" width="85%"  />


