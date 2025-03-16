![Use_Case_Diagram](https://github.com/user-attachments/assets/b5df6fa2-48a9-40f4-a787-3a7241eca16a)

Below is the **PlantUML code** used to generate the **Use Case Diagram**:

```plantuml
@startuml
left to right direction

actor " Guest User" as GuestUser
actor " Registered User" as RegisteredUser
actor " Administrator" as Admin

rectangle USECASES {
    usecase " Register" as UC1
    usecase " Recover Password" as UC2
    usecase " View Public Requests" as UC3
    usecase " Post Assistance Request" as UC4
    usecase " Volunteer for Request" as UC5
    usecase " Change Profile Information" as UC6
    usecase " Rate and Review" as UC7
    usecase " Filter and Search" as UC8
    usecase " Attach Photos to Tasks" as UC9
    usecase " Add/Remove to/from Bookmarks" as UC10
    usecase " Ban User" as UC11
    usecase " Confirm Task Completion" as UC12
    usecase " Select Assignee" as UC13
    usecase " Edit Notification Preferences" as UC14
    usecase " Report User" as UC15
    usecase " View User Profile" as UC16
    usecase " Follow/Unfollow Users" as UC17
    usecase " Delete Account" as UC18
    usecase " Comment on Requests" as UC19
    usecase " View Task Feed" as UC20
    usecase " Log in" as UC21
    usecase "Log Out" as UC22
    usecase "Cancel Assistance Requests" as UC23
    usecase "Update Assistance Requests" as UC24
}

' Includes Relationships
UC4 --> UC12 : <<Includes>>
UC4 --> UC13 : <<Includes>>
UC12 --> UC7 : <<Includes>>
UC5 --> UC7 : <<Includes>>

' Extends Relationships
UC2 ..|> UC21 : <<Extends>>
UC5 ..|> UC20 : <<Extends>>
UC8 ..|> UC20 : <<Extends>>
UC16 ..|> UC8 : <<Extends>>
UC5 ..|> UC8 : <<Extends>>
UC10 ..|> UC20 : <<Extends>>
UC17 ..|> UC16 : <<Extends>>
UC18 ..|> UC21 : <<Extends>>
UC15 ..|> UC16 : <<Extends>>
UC23 ..|> UC4 : <<Extends>>
UC24 ..|> UC4 : <<Extends>>
UC22 ..|> UC21 : <<Extends>>
UC9 ..|> UC4 : <<Extends>>
UC19 ..|> UC20 : <<Extends>>

' Actor to Use Case Associations
GuestUser --> UC3
GuestUser --> UC1
RegisteredUser --> UC21
RegisteredUser --> UC4
RegisteredUser --> UC6
RegisteredUser --> UC14
RegisteredUser --> UC20
Admin --> UC11

@enduml
