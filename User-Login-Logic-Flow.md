This page contains the logic flow for the user login screen

```mermaid
flowchart TD
enter-username[Enter Username] --> enter-password[Enter Password]
enter-password --> click-login[Click Login]
click-login --> ui-validates-fields[UI Validates Fields]
ui-validates-fields --> fields-are-valid-client{Fields are Valid?}
fields-are-valid-client -- No --> display-validation-warnings[Display Validation Warnings]
fields-are-valid-client -- Yes --> form-data-sent-to-server[Form Data Sent To Server API]
display-validation-warnings --> user-updates-fields[User Updates Fields]
user-updates-fields --> click-login
form-data-sent-to-server --> server-checks-credentials[Server Checks Credentials]
server-checks-credentials --> credentials-are-valid-server{Credentials are Valid?}
credentials-are-valid-server -- No --> server-checks-failed-logins[Server Checks Number of Failed Logins Since Last Success]
server-checks-failed-logins --> too-many-failed-logins{Too Many Failed Logins}
too-many-failed-logins -- No --> server-increments-failed-login-count[Server Increments Failed Login Count]
server-increments-failed-login-count --> server-returns-401-to-client[Server Returns 401 Unauthorized To client, with message]
server-returns-401-to-client --> display-login-error[Display Login Error]
too-many-failed-logins -- Yes --> server-locks-account[Server Locks Account]
server-locks-account --> server-returns-401-to-client-locked[Server Returns 401 Unauthorized To client, with locked message]
server-returns-401-to-client-locked --> display-login-error[Display Login Error]
display-login-error --> user-updates-fields
credentials-are-valid-server -- Yes --> server-check-if-user-is-banned{server-check-if-user-is-banned}
server-check-if-user-is-banned -- Yes --> server-returns-403-to-client[Server Returns 403 Forbidden To client, with banned message]
server-returns-403-to-client --> display-login-error[Display Login Error]
server-check-if-user-is-banned -- No --> server-resets-last-successful-login-date[Server Resets Last Successful Login Date]
server-resets-last-successful-login-date --> server-returns-logged-in-user-details-to-client[Server Returns 200-OK, and Logged In User Details To Client]
server-returns-logged-in-user-details-to-client --> client-navigates-to-profile-page[Client Navigates To Profile Page]
```