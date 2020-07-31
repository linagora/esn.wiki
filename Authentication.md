Web applications can use OIDC or basic authentication to provide user authentication. The current page gives instructions on own to configure OIDC provider and Web applications for this.

## OIDC

For development purposes, Keycloak is one of the best and quick candidate to set up things.
In order to use OIDC, you must start a keycloak server and then create an OIDC client:

### Start keycloak

```js
docker run -p 8888:8080 -e KEYCLOAK_USER=admin -e KEYCLOAK_PASSWORD=admin jboss/keycloak
```

You will be able to login on http://localhost:8888/auth/admin/master/console/ as administrator with admin:admin credentials.

### Create client

We are going to create an `openpaas` client by importing it from a XYZ.

1. Go to http://localhost:8888/auth/admin/master/console/#/realms/master/partial-import
2. Select the XYZ file
3. Toggle the 'Import clients (6)' to `ON`, set the 'If resource exists' to `Skip`
4. Click on import

If all is OK, you will find the `openpaas` client in http://localhost:8888/auth/admin/master/console/#/realms/master/clients.
The client is now configured to handle things related to application running on http://localhost:9900. If your Web application is running on another URL, please update it.
