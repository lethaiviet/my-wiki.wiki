```
@startuml
skinparam linetype polyline
skinparam linetype ortho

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

redux -d-> "React Components"
redux -d-> "API Layer"
redux -d-> "Sportlight"
@enduml

```