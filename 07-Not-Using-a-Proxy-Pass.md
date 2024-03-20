# `Not Using a Proxy Pass`

> [!IMPORTANT]
> This package is set up to use a proxy pass to the backend by default using `/api`.  
> This means that all traffic to `<frontend url>/api` will be directed to `<backend_url>`.  

To configure the package for not using a proxy pass, you will need to set `backendUrl` prop on `SSOProvider` component and `login` function.  
If you are using a proxy pass other than `/api` you can also set that here.

```JavaScript
// Example usage:
<SSOProvider backendURL="http://localhost:3000" idpHint="idir">
  <App />
</SSOProvider>

// Example usage: 
login({ backendURL: "http://localhost:3000", idpHint: "idir" });
```

<br />

[Return Home](https://github.com/bcgov/citz-imb-sso-react/wiki)  
[Previous Page - Setting Up a Proxy Pass](https://github.com/bcgov/citz-imb-sso-react/wiki/06-Setting-Up-a-Proxy-Pass)  
[Next Page - Custom Refresh Expiry Function](https://github.com/bcgov/citz-imb-sso-react/wiki/08-Custom-Session-Expiry-Function)