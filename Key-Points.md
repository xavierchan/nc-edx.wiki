### 1. SSO

#### 1.1 Create and Register a Client

In your browser, go to http://{LMS_HOST}/admin/oauth2/client/.
```shell
Select Add client.
Leave the User field blank.
For Client Name, enter E-Commerce Service.
For URL, enter http://{ECOMMERCE_HOST}.
For Redirect URL, enter http://{ECOMMERCE_HOST}/complete/edx-oidc/. This is the OIDC client endpoint.
The system automatically generates values in the Client ID and Client Secret fields.
For Client Type, select Confidential (Web applications).
Select Save.
```

#### 1.2 Designate the Client as Trusted
After you create your client, designate it as trusted. Trusted clients bypass the user consent form that usually appears after the system validates the user’s credentials.

To designate your client as trusted, follow these steps.

In your browser, go to http://{LMS_HOST}/admin/oauth2_provider/trustedclient/add/.
In the OAuth 2.0 clients list, select the redirect URL for the client that you just created.
Select Save.

|Setting|Description|Value|
|:-:|:-:|:-:|
|SOCIAL_AUTH_EDX_OIDC_KEY|OAuth 2.0 client key|The Client ID field in the Create and Register a Client section.|
|SOCIAL_AUTH_EDX_OIDC_SECRET|OAuth 2.0 client secret|The value from the Client Secret field in the Create and Register a Client section.|
|SOCIAL_AUTH_EDX_OIDC_URL_ROOT|OAuth 2.0 authentication URL|For example, http://{LMS_HOST}/oauth2.|
|SOCIAL_AUTH_EDX_OIDC_ID_TOKEN_DECRYPTION_KEY|OIDC ID token decryption key, used to validate the ID token|The same value as SOCIAL_AUTH_EDX_OIDC_SECRET.|
|SOCIAL_AUTH_EDX_OIDC_ISSUER|OIDC ID token issuer|For example, http://{LMS_HOST}/oauth2.|
|SOCIAL_AUTH_EDX_OIDC_LOGOUT_URL|User logout URL|For example, http://{LMS_HOST}/logout.|

