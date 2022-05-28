This page describes the integration with Kratos for API clients (e.g. **React Native**, Android, iOS).

***

## Important Notes
* This integration method **must not** be used for implementation in a browser due to security risks.
* Full REST API documentation can be found [here](https://www.ory.sh/docs/kratos/reference/api).
* There is an [official Node client](https://www.npmjs.com/package/@ory/client) that might be worth looking at.
* The API integration is not capable of implementing social sign in as of now. (If you find a way to store cookies, you can try to use the browser flow)

## Flow Description

![](https://github.com/mindtastic/bouncer/blob/docs/auth-flows/docs/images/kratos-api-flow.PNG)

## Major Endpoints

Returned payload will be in JSON format.

### User Registration

Initialize flow:
`GET /self-service/registration/api`

Submit registration:
`POST /self-service/registration?flow=<flowId>`

### User Login

Initialize flow:
`GET /self-service/login/api`

Submit login:
`POST /self-service/login?flow=<flowId>`