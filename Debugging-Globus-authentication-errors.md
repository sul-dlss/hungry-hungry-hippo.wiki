# Globus authentication debugging

Sometimes we encounter issues with Globus related to authentication (see: [this related Honeybadger alert](https://app.honeybadger.io/projects/128495/faults/127424128)) which includes an error message like:

```
GlobusClient::Errors::UnauthorizedError: There was a problem with the access token: {"errors": [{"code": "UNAUTHORIZED", "status": "401", "title": "Unauthorized", "id": "a8a52053-fca8-4a03-9234-181348e7995c", "detail": "Basic auth failed"}], "error": "unauthorized", "error_description": "Unauthorized"} 
```

## Get the client_id and client_secret for the environment

```
vault kv get puppet/application/h3/[prod|stage|qa]/globus-client-id
vault kv get puppet/application/h3/[prod|stage|qa]/globus-client-secret
```

## Attempt to acquire a token

```
curl --user [CLIENT_ID] --data-urlencode grant_type=client_credentials --data-urlencode scope=profile https://auth.globus.org/v2/oauth2/token
```

You will be prompted for a password, paste the client_secret you acquired:
```
Enter host password for user 'CLIENT_ID':
```

### On success

If the above call succeeds, you will get a message like:
```
{"access_token":"SOME_LONG_TOKEN_CODE","scope":"profile","expires_in":172800,"token_type":"Bearer","resource_server":"auth.globus.org","other_tokens":[]}
```

### On failure

If the above call fails, you will get a message that matches the HB error like:
```
{"errors": [{"code": "UNAUTHORIZED", "title": "Unauthorized", "status": "401", "id": "3caaf40c-fd7f-40e4-be25-48ef9d193743", "detail": "Basic auth failed"}], "error": "unauthorized", "error_description": "Unauthorized"}
```

# Resolution

- Work with OPs to mint a new client secret for the environments client_id to ensure the secret is current and valid
- Work with [Globus Support](https://support.globus.org/hc/en-us/requests/new) to help determine additional causes.