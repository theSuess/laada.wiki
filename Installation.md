The easiest way to get started is by using a container runtime.

OCI images are published for each release and sometimes from the main branch (mainly after adding new features but not on every change, as container builds can take 2h+)

The images are published here: https://github.com/theSuess/laada/pkgs/container/laada

## Azure AD Configuration

To run laada, you need to first set up an application registration in your Azure AD Tenant

The following permissions are required for full functionality:

![image](https://user-images.githubusercontent.com/1364576/161429542-6681937c-c144-4d9b-bb65-eade01e75b5f.png)

Group permissions can be removed if support for groups is not needed.

You will also need your application id, tenant id and an application secret.

## Starting the server

The minimal configuration required to start a server can be applied like this:

```bash
podman run -it --rm \
  -e LAADA_TENANT_ID="XXX" \
  -e LAADA_CLIENT_ID="XXX" \
  -e LAADA_CLIENT_SECRET="XXX" \
  -p 8080:8080 \
  -p 3389:3389 \
  ghcr.io/thesuess/laada:main
```

This will start the server and listen on port 8080/http and 3389/ldap respectively


## Connecting clients

LDAP clients can anonymously bind to the server. The default base DN is `dc=laada,dc=suess,dc=wtf` and searches in any other tree will fail. To restrict access by groups, you can specify the group ID as the `ou` for your search base. For example, `ou=e67150bd-7bbe-4c02-b529-fa8fb969a6e3,dc=laada,dc=suess,dc=wtf` will only list users in the group with ID `e67150bd-7bbe-4c02-b529-fa8fb969a6e3`.