This page contains the logic flow for the user login screen

TBC.

```mermaid
flowchart TD
enter-username[Enter Username] --> enter-password[Enter Password]
enter-password --> click-login[Click Login]
click-login --> ui-validates-fields[UI Validates Fields]
ui-validates-fields --> fields-are-valid{Fields are Valid?}
fields-are-valid -- No --> display-validation-warnings[Display Validation Warnings]
fields-are-valid -- Yes --> form-data-sent-to-server[Form Data Sent To Server]
display-validation-warnings --> user-updates-fields[User Updates Fields]
user-updates-fields --> click-login
```