# Use Case demo-program
![Diagram 2023-04-14 10-25-16](https://user-images.githubusercontent.com/58067326/231989875-7abf31d3-efa0-4796-af49-04808f6ae42c.png)

## Beskrivelse Case 1
1. Aktør vælger fag.
2. Aktør søger og får returneret den passende værdi.
3. Aktør kan læse data og bliver efter input sat tilbage til menu.

### Slutresultat
Success: Aktør får adgang til ønskede værdi.  
Fejl: Aktør får ikke den ønskede værdi eller data er ubrugelig




## Beskrivelse Case 2
1. Aktør vælger lærer.
2. Aktør søger og får returneret den passende værdi.
3. Aktør kan læse data og bliver efter input sat tilbage til menu.

### Slutresultat
Success: Aktør får adgang til ønskede værdi.  
Fejl: Aktør får ikke den ønskede værdi eller data er ubrugelig



## Beskrivelse Case 3
1. Aktør vælger elev.
2. Aktør søger og får returneret den passende værdi.  
3. Aktør kan læse data og bliver efter input sat tilbage til menu.

### Slutresultat
Success: Aktør får adgang til ønskede værdi.  
Fejl: Aktør får ikke den ønskede værdi eller data er ubrugelig


%%{init: {'theme': 'base'}}%%
---
title: Use Case Diagram for To-Do List Management with Login Dependency
---
actor User

subgraph WebApplication [Web Application]
    Login(Login)
    Logout(Logout)
    ViewToDoList(View To-Do List)
    AddToDoItem(Add To-Do Item)
    EditToDoItem(Edit To-Do Item)
    DeleteToDoItem(Delete To-Do Item)
    MarkToDoItemCompleted(Mark To-Do Item as Completed)
    FetchWeatherData(Fetch Weather Data)
    UpdateSettings(Update Settings)
    HandleLoginError(Handle Login Error)
    AddToDoSuccess(Add To-Do Item Success)
    AddToDoFailure(Add To-Do Item Failure)
end

User --> Login
User --> Logout
User --> ViewToDoList
User --> FetchWeatherData
User --> UpdateSettings

Login <--|include| AddToDoItem
Login <--|include| EditToDoItem
Login <--|include| DeleteToDoItem
Login <--|include| MarkToDoItemCompleted

AddToDoItem --> AddToDoSuccess
AddToDoItem --> AddToDoFailure

AddToDoSuccess --> ViewToDoList
AddToDoFailure --> ViewToDoList



