```@startuml

package "redux" {
  component "Redux Store" {
      [Store]
      [Reducers]
  }
  
  component "Actions" {
      [addTodo]
      [deleteTodo]
  }
}

package "Reducers" {
    [todosReducer]
}

package "API Layer" {
    [LSlibs]
}

package "Sportlight" {
    [ss]
}

package "React Components" {
    [Provider]
    [App]
    [Panel]
    [Overlay]
}

@enduml
```