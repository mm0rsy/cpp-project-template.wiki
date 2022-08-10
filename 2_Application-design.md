## Summery
<!- TODO: write a small description about the application ->


## UML

### Class Diagram
```plantuml
@startuml

class application::MyApplication {
    + Run(): int
    - application_name_: string
    - application_cycle_: milliseconds
    - application_cycle_counter_: int
    - initialization_success_: bool
}

main --> application::MyApplication : <<uses>>
@enduml
```

### Sequence Diagram
```plantuml
@startuml

actor user
participant main
box application 
    participant MyApplication
endbox

user --> main
== start execution ==
activate main
main --> MyApplication : construction
activate MyApplication
deactivate main
main <-- MyApplication
deactivate MyApplication
activate main
main --> MyApplication : Run()
activate MyApplication
MyApplication --> MyApplication : while(true)
...
== at termination ==
main <-- MyApplication : return
deactivate MyApplication
main --> user
deactivate main
@enduml
```