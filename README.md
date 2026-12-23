# Authentication for Spring Boot App with Authgear and OAuth2

## What is Authgear?

Authgear is a free-to-use identity platform to manage access to your applications. It uses a special OpenID Connect (OIDC) protocol and OAuth 2.0 Authorization Framework to confirm who users are and allow/disallows them access to protected resources. 

This example uses [Spring MVC](https://docs.spring.io/spring-framework/reference/web/webmvc.html) 
with [Thymeleaf](https://www.thymeleaf.org/) and [Spring Security](https://docs.spring.io/spring-security/reference/) 
to build a regular web application and it uses Authgear to **add authentication with the login page** provided by Authgear. 
It targets Spring Boot 4 and Java 17 or later.

## How to run the project

1. In the [Authgear Portal](https://portal.authgear.com/), create an application with the **Java (Spring Boot)** card.
2. On its **Settings** tab, add `http://localhost:8080/login/oauth2/code/authgear` to **Authorized Redirect URIs**
   and `http://localhost:8080/` to **Post Logout Redirect URIs**.
3. Set the application's values as environment variables and start the app:

   ```sh
   export AUTHGEAR_ENDPOINT=https://myapp.authgear.cloud  # no trailing slash
   export AUTHGEAR_CLIENT_ID=<client id>
   export AUTHGEAR_CLIENT_SECRET=<client secret>
   ./mvnw spring-boot:run
   ```

4. Open http://localhost:8080/ and click **Login**.

For a step-by-step guide, see the Authgear docs:
https://docs.authgear.com/get-started/regular-web-app/java-spring-boot
