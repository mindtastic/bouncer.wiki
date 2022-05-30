This page describes the integration with Kratos for API clients (e.g. **React Native**, Android, iOS).

***

## Important Notes
* This integration method **must not** be used for implementation in a browser due to security risks.
* Full REST API documentation can be found [here](https://www.ory.sh/docs/kratos/reference/api).
* There is an [official Node client](https://www.npmjs.com/package/@ory/client) that might be worth looking at.
* The API integration is not capable of implementing social sign in as of now. (If you find a way to store cookies, you can try to use the browser flow)

## Flow Description
Stages of the API flow:
1. **Initialization** _without redirect_ and _cookies_;
2. **Form rendering** using for example native iOS, Android, ... components;
3. **Form submission** as _application/json_ and _payload validation_.
![](https://github.com/mindtastic/bouncer/blob/main/docs/images/kratos-api-flow.PNG)

## Major Endpoints

Returned payload will be in JSON format.

### User Registration

**Initialize flow:**

_Mobile Application makes a request to the flow's initialization endpoint. Status 200 ok is returned, with an application/json payload. The client uses this information to render the UI, see example react snipped: [form-rendering](https://www.ory.sh/docs/kratos/self-service#form-rendering-2)

`GET /self-service/registration/api`

**Submit registration:**

Allows the creation of a new user by submitting the registration form formatted and send as Content-Type: application/json to the following endpoint.

`POST /self-service/registration?flow=<flowId>`

On success, that endpoint should return HTTP 200 Status OK response with the success application/json response payload in the body.

### User Login

**Initialize flow:**

Initializes the Login Flow by requesting a valid flow ID. The _ method: password _ should be part of the payload. Status 200 ok is returned, with an application/json payload to render the UI. 

`GET /self-service/login/api`

**Submit login:**

Allows user login by submitting the login form as application/json attached payload to the following endpoint.

`POST /self-service/login?flow=<flowId>`

For API Clients, Ory Kratos _responds with a JSON payload_ which includes the identity which just authenticated, the **session**, and the Ory Kratos **Session Token** .

### User Logout 
To revoke a Session Token the logout API endpoint must be called. [Docs](https://www.ory.sh/docs/kratos/reference/api#operation/submitSelfServiceLogoutFlowWithoutBrowser).

`DELETE self-service/logout/api `