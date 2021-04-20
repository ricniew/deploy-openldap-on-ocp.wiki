# Sample LDIF file

## 1. General

This [LDIF file](https://github.com/ricniew/deploy-openldap-on-ocp/blob/master/openldap/ldif/openldap_sample_template.ldif) found in the  `../openldap/ldif` folder is **not** imported by default. It creates the following components:

| | |
|--|--|
|<table> <tr><th>Groups</th><th>Users</th><tr><td>support </td><td>marcella <BR> amir <BR> eric <BR> kevin <BR> wale <BR> valerio <BR> bart <BR> yuki <BR> oneil <BR> caterina <BR> sandra <BR> walter <BR> jens <BR> kirk <BR> sergio <BR> ioan <BR> andrea <BR> richard</td><tr><td>operations</td><td>igor</td><tr><td>security</td><td>alexa</td><tr><td>developers </td><td>roberto</td></tr> </table>| <table> <tr><th>Groups & Users</th></tr><tr><td>![image-grpusr](https://github.com/ricniew/deploy-openldap-on-ocp/blob/master/openldap/images/groups-users.png)</td></tr> </table>|

<!--  
| ou=groups | ou=users |
| --------- | -------- |
| operations | igor |
| security | alexa |
| support | marcella <BR> amir <BR> eric <BR> kevin <BR> wale <BR> valerio <BR> bart <BR> yuki <BR> oneil <BR> caterina <BR> sandra <BR> walter <BR> jens <BR> kirk <BR> sergio <BR> ioan <BR> andrea <BR> richard |
| developers | roberto |
-->

## 2. Connection and Filter details

Below settings which are based on the **default settings** used in the [deploy_openldap.sh](https://github.com/ricniew/deploy-openldap-on-ocp/blob/master/openldap/deploy_openldap.sh) script:

    TYPE="default"
    BASEDN="dc=example,dc=com"
    BINDDN="cn=admin,dc=example,dc=com"
    BINDDNPW="passw0rd"
    LDAPSERVER="ldap://openldap.openldap:389"
    GRP_FILTER="(&(cn=%v)(objectclass=groupOfUniqueNames))"
    GRP_IDM="*:cn"
    GRP_MEMBER_IDM="groupOfUniqueNames:uniqueMember"
    USR_FILTER="(&(uid=%v)(objectclass=inetOrgPerson))"
    USR_IDM="*:uid"

## 3. Add groups and users defined in the LDIF sample file

Bellow commands are based on the **default settings** used in the [deploy_openldap.sh](https://github.com/ricniew/deploy-openldap-on-ocp/blob/master/openldap/deploy_openldap.sh) script (e.g namespace = "openldap"):

    cd openldap
    pod=`oc get pod -l app=openldap -o jsonpath="{.items[0].metadata.name}" -n openldap`
    oc -n openldap cp ./ldif/openldap_sample.ldif $pod:/tmp/sample.ldif
    oc -n openldap rsh $pod ldapadd -D "cn=admin,dc=example,dc=com" -w passw0rd -f /tmp/sample.ldif


## 3. Usefull LDAP commands

Bellow commands are based on the **default variable settings** used in the [deploy_openldap.sh](https://github.com/ricniew/deploy-openldap-on-ocp/blob/master/openldap/deploy_openldap.sh) script:

    # - list groups (executed on the `openldap` pod)
    ldapsearch -LLL -x -H ldap:// -D "cn=admin,dc=example,dc=com" -w passw0rd -b "dc=example,dc=com" "(memberOf=cn=support,ou=groups,dc=example,dc=com)" dn | grep dn
    
    # - list objects and limit output to 10 rows (executed on any pod in the OCP cluster)
    ldapsearch -LLL -x -H ldap://openldap.openldap:389 -D "cn=admin,dc=example,dc=com" -w passw0rd -b "dc=example,dc=com" "objectclass=*" 1.1 -z 10
    
    # - Change users password (executed on the `openldap` pod)
    ldappasswd -D "cn=admin,dc=example,dc=com" -w passw0rd -s welcome123  -x "uid=richard,ou=users,dc=example,dc=com"
