This page describes the integration with Kratos for clients with a browser (e.g. **ReactJS**).

***

## Important Notes
* This integration method requires a browser to store cookies. Thus, it **cannot** be used for API clients (React Native).
* Full REST API documentation for Browser integration can be found [here](https://www.ory.sh/docs/kratos/reference/api).
* There is an [official Node client](https://www.npmjs.com/package/@ory/client) for Webpack that might be worth looking at.

## Flow Description

![](https://github.com/mindtastic/bouncer/blob/docs/auth-flows/docs/images/kratos-browser-flow.PNG)

## Major Endpoints

_Note:_ Flow initialization will return a HTTP '303 - See Other' response. To receive the payload in JSON format with a 200 status code, pass the header:

`Accept: application/json`

### User Registration

Initialize flow:
`GET /self-service/registration/browser`

Submit registration:
`POST /self-service/registration?flow=<flowId>`

### User Login

Initialize flow:
`GET /self-service/login/browser`

Submit login:
`POST /self-service/login?flow=<flowId>`