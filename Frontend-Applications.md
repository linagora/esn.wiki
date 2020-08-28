## Development

### Authentication

To authenticate in development mode in your SPA, you just have to install an additional module.
Basic authentication is provided by a dedicated SPA https://github.com/OpenPaaS-Suite/esn-frontend-login which is defined in the project devDependencies. In order to make it work with the `webpack-dev-server` launched by the `npm run serve` command, you will have to generate it like this from your SPA:

```sh
cd ./node_modules/esn-frontend-login && npm install && npm run build
```

You can now `npm run serve` in your SPA. The `/login` URL will be handled by the `esn-frontend-login` application.

### npm run serve

After merging PRs related to docker-compose task, we can not use http://localhost:9900 for each SPA anymore.

Instead, we need to specify the corresponding path for each SPA ([same as we did for dev server](https://ci.linagora.com/linagora/lgs/openpaas/esn/-/wikis/Frontend-Split/Continuous-Depoyment-on-dev))

For example:

- account: http://localhost:9900/account/
- calendar: http://localhost:9900/calendar/
- inbox: http://localhost:9900/inbox/
- contacts: http://localhost:9900/contacts/
- admin: http://localhost:9900/admin/
- mailto: http://localhost:9900/mailto/
- login: http://localhost:9900/login/
- calendar-public: http://localhost:9900/excal/

_Note: Don't forget the last forward slash, the SPA can still work without it in some cases, but it's better to keep it._