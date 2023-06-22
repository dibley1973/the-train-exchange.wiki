This page contains the logic flow for the user registration screen.

**WORK IN PROGRESS**

```mermaid
flowchart TD
enter-username[Enter Username] --> enter-email-address[Enter Email Address]
enter-email-address --> enter-password[Enter Password]
enter-email-address --> enter-date-of-birth[Enter Date of Birth]
enter-date-of-birth --> enter-password-confirmation[Enter Password Confirmation]
enter-password-confirmation --> click-register[Click Register]
click-register --> ui-validates-fields[UI Validates Fields]
ui-validates-fields --> fields-are-valid-client{Fields are Valid?}
fields-are-valid-client -- No --> display-validation-warnings[Display Validation Warnings]
fields-are-valid-client -- Yes --> form-data-sent-to-server[Form Data Sent To Server API]
display-validation-warnings --> user-updates-fields[User Updates Fields]
user-updates-fields --> click-register
form-data-sent-to-server --> server-checks-email-uniqueness[Server Checks Email Address Uniqueness]
server-checks-email-uniqueness --> email-is-unique{Email is unique?}
email-is-unique -- No -->  server-returns-400-bad-request-to-client[Server returns Bad request 400 to client with message about email address]
email-is-unique -- Yes --> server-checks-username-uniqueness[Server Checks Username Uniqueness]
server-returns-400-bad-request-to-client --> display-registration-error[Display Registration Error]
display-registration-error --> user-updates-fields

```