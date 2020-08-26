## Development

### Authentication

To authenticate in development mode in your SPA, you just have to install an additional module.
Basic authentication is provided by a dedicated SPA https://github.com/OpenPaaS-Suite/esn-frontend-login which is defined in the project devDependencies. In order to make it work with the `webpack-dev-server` launched by the `npm run serve` command, you will have to generate it like this from your SPA:

```sh
cd ./node_modules/esn-frontend-login && npm install && npm run build
```

You can now `npm run serve` in your SPA. The `/login` URL will be handled by the `esn-frontend-login` application.