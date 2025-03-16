```mermaid
classDiagram
    class User {
        +userId : int
        +name : String
        +surname : String
        +username : String
        +email : String
        +phoneNumber : String
        +password : String
        +register() : void
        +login() : boolean
        +recoverPassword() : void
    }

    class Guest {
        +viewPublicRequests() : void
    }

    class RegisteredUser {
        +postRequest() : void
        +volunteerForRequest() : void
        +viewDashboard() : void
        +cancelTask() : void
        +updateTask() : void
    }

    class Administrator {
        +manageUserAccounts() : void
        +moderateContent() : void
    }

    class Task {
        +taskId : int
        +title : String
        +description : String
        +category : String
        +location : String
        +deadline : Date
        +requirements : String
        +urgencyLevel : int
        +volunteerNumber : int
        +status : String
        +assignee : RegisteredUser
        +createTask() : void
        +editTask() : void
        +deleteTask() : void
        +confirmCompletion() : void
        +changeAssignee() : void
    }

    class Volunteer {
        +volunteerId : int
        +acceptTask() : void
    }

    class Notification {
        +notificationId : int
        +content : String
        +timestamp : Date
        +sendNotification() : void
    }

    class Search {
        +searchByKeyword() : Task[]
        +searchByLocation() : Task[]
        +searchByCategory() : Task[]
    }

    class Review {
        +reviewId : int
        +score : int
        +comment : String
        +submitReview() : void
    }

    class Bookmark {
        +bookmarkId : int
        +task : Task
        +addBookmark() : void
        +removeBookmark() : void
    }

    User <|-- Guest
    User <|-- RegisteredUser
    RegisteredUser <|-- Administrator

    RegisteredUser "1" -- "many" Task : creates
    RegisteredUser "1" -- "many" Volunteer : volunteers
    Task "1" -- "many" Volunteer : assignedTo
    RegisteredUser "1" -- "many" Review : writes
    RegisteredUser "1" -- "many" Notification : receives
    RegisteredUser "1" -- "many" Bookmark : saves
```
