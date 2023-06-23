```mermaid
flowchart TD
    Landing_Page[Landing page] -->|User clicks sign in| Sign_In_Page(Sign in page)
    Landing_Page -->|User clicks register| Register_Page(Register page)
    Landing_Page --> |user uses search bar| Search_Results_Page(search result page)
    Landing_Page --> |user clicks about page|About(about page)
    Sign_In_Page -->|User clicks register| Register_Page
    
    Sign_In_Page -->|User signs in| User_Home_Page(user home page)
    Sign_In_Page --> |user uses search bar| Search_Results_Page(search result page)
    Register_Page -->|user registers| Sign_In_Page
    User_Home_Page --> |User clicks settings| Settings(settings)
    User_Home_Page --> |User clicks active items| Active_Items(Active_Items)
    User_Home_Page --> |User clicks Saved items| Saved_Items(Saved Items)
    User_Home_Page --> |User clicks Messages| Message_Page(active chats list page)
    Message_Page -->|user clciks individual chat| Chat_Page(individual chat page)
    Active_Items -->|user clicks on one of their own items| Users_Item_Page(users item page)
    Search_Results_Page --> |user clicks on item|Item_Page
    Saved_Items -->|user clicks on item| Item_Page(item page)
    Chat_Page--> |user clicks on item|Item_Page

  
```
