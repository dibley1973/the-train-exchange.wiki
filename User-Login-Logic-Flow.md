This page contains the logic flow for the user login screen

TBC.

```mermaid
flowchart TD
enter-username[Enter Username] --> enter-password[Enter Password]
enter-password --> click-login[Click Login]
click-login --> ui-validates-fields[UI Validates Fields]
ui-validates-fields --> fields-are-valid{Fields are Valid?}

```