# `Setting Up a Proxy Pass`

> [!IMPORTANT]
> This package is set up to use a proxy pass to the backend by default using `/api`.  
> This means that all traffic to `<frontend url>/api` will be directed to `<backend_url>`.  
> If your application is not using a proxy pass, or is using a different proxy follow the steps below.

The following steps will help you set up a proxy pass using `vite` as your development server and `nginx` as your production server.

### `Vite`

Add this configuration to the `server` property of your vite config and be sure to replace `<backend-service-name>` and `<backend-port>`.  
For docker containers, this is the service name from the compose file.

```JavaScript
proxy: {
  "/api": {
    target: "http://<backend-service-name>:<backend-port>/",
    changeOrigin: true,
    rewrite: (path) => path.replace(/^\/api/, ""),
  },
},
```

### `Nginx`

Add this configuration to the `server` property of your nginx config and be sure to replace `<backend-service-name>` and `<backend-port>`.  
For docker containers, this is the service name from the compose file.

```
location /api/ {
  proxy_pass http://<backend-service-name>:<backend-port>/;
  proxy_set_header Host $host;
}
```

<br />

[Return Home](https://github.com/bcgov/citz-imb-sso-react/wiki)  
[Previous Page - Getting User Information](https://github.com/bcgov/citz-imb-sso-react/wiki/5-Getting-User-Information)  
[Next Page - Not Using a Proxy Pass](https://github.com/bcgov/citz-imb-sso-react/wiki/7-Not-Using-a-Proxy-Pass)