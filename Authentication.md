Web applications can use OpenID Connect (OIDC) or cookie-based authentication to provide user authentication. The current page gives instructions on own to configure OIDC provider and Web applications for this.

## OIDC

For development purposes, [Keycloak](https://www.keycloak.org/) is one of the best and quick candidate to quickly setup things.
In order to use OIDC, you must start a keycloak server and then create an OIDC client:

### Start keycloak

```js
docker run -p 8888:8080 -e KEYCLOAK_USER=admin -e KEYCLOAK_PASSWORD=admin jboss/keycloak
```

You will be able to login on http://localhost:8888/auth/admin/master/console/ as administrator with `admin` user and `admin` password.

### Create client

We are going to create an `openpaas` client by importing it from a https://gist.github.com/chamerling/60b716f5c2c933bc30e192a4f7969f04.

1. Download the JSON file from https://gist.github.com/chamerling/60b716f5c2c933bc30e192a4f7969f04
2. Go to http://localhost:8888/auth/admin/master/console/#/realms/master/partial-import
3. Select the realm-export.json file you just downloaded from step 1
4. Toggle the 'Import clients (6)' to `ON`, set the 'If resource exists' to `Skip`
5. Click on import

If all is OK, you will find the `openpaas` client in http://localhost:8888/auth/admin/master/console/#/realms/master/clients.
The client is now configured to handle things related to application running on http://localhost:9900. If your Web application is running on another URL, please update it.

### Create users

In order to use keycloak with openpaas in development mode, you will have to manually create some users in keycloak. As admin:

1. Go to http://localhost:8888/auth/admin/master/console/#/create/user/master
2. Fill the fields with a user which already exists in OP database, like `user1@open-paas.org`. 
3. Toggle the `Email Verified`
4. Save
5. Once created, open the user, and go to the 'Credentials' tab to set a password, an toggle off the `Temporary` toggle.

You can now login with this user in keycloak, and then in OpenPaaS Web applications.

### Configure OpenPaaS backend

Note: This will be deprecated once https://ci.linagora.com/linagora/lgs/openpaas/esn/merge_requests/1267 and related are merged.

Take a look at the instructions on http://docs.open-paas.org/apis/auth/oidc/#authenticating-incoming-rest-api-calls
You have to get the `client_secret` from your current `openpaas` client in keycloak and replace the values in the configuration (if you followed the instructions, the `client_secret` should be `0424a4c0-54f4-4fc5-8dab-29f994b5886a`)

### Configure Web applications

Web application must be configured to use the OIDC provider (keycloak); This is possible using the `.env` file at the root of any Web application. In order to use OIDC, you have to update the `.env` file like:

```
# Auth provider, possible values are "oidc" or "basic"
AUTH_PROVIDER="oidc"

# Auth provider settings
AUTH_PROVIDER_SETTINGS={"authority": "http://localhost:8888/auth/realms/master", "client_id": "openpaas", "redirect_uri": "http://localhost:9900/#/auth/oidc/callback", "post_logout_redirect_uri": "http://localhost:9900/", "response_type": "id_token token", "scope": "openid email profile"}
```

Please update the values in `AUTH_PROVIDER_SETTINGS` if you did not followed the instructions above.
