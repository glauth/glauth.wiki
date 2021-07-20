Using Docker:

```
docker run \
    -d \
    -p 389:389 \
    --name ldap-service \
    --hostname ldap-service \
    --env LDAP_ORGANISATION="GLauth" \
    --env LDAP_DOMAIN="glauth.com" \
    --env LDAP_ADMIN_PASSWORD="password" \
    --env LDAP_BASE_DN="dc=glauth,dc=com" \
    -v $PWD/data/config:/etc/ldap/slapd.d \
    -v $PWD/data/db:/var/lib/ldap \
    osixia/openldap:latest
```

Setup a management container:

```
docker run \
    -d \
    -p 443:443 \
    --name phpldapadmin-service \
    --hostname phpldapadmin-service \
    --link ldap-service:ldap-host \
    --env PHPLDAPADMIN_LDAP_HOSTS=ldap-service \
    osixia/phpldapadmin:latest
```

Test query:

```
ldapsearch -H ldap://localhost -bdc=glauth,dc=com -D cn=admin,dc=glauth,dc=com -w password "(objectclass=*)"
```

To add users, groups, and other objects visit `https://<your host>`