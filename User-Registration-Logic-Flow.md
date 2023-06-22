This page contains the logic flow for the user registration screen.

**WORK IN PROGRESS**

```mermaid
flowchart TD
enter-username[Enter Username] --> enter-email-address[Enter Email Address]
enter-email-address --> enter-password[Enter Password]
enter-password --> enter-password-confirmation[Enter Password Confirmation]
enter-password-confirmation --> click-register[Click Register]
click-register --> ui-validates-fields[UI Validates Fields]
ui-validates-fields --> fields-are-valid-client{Fields are Valid?}
fields-are-valid-client -- No --> display-validation-warnings[Display Validation Warnings]
fields-are-valid-client -- Yes --> form-data-sent-to-server[Form Data Sent To Server API]
display-validation-warnings --> user-updates-fields[User Updates Fields]
user-updates-fields --> click-register
```