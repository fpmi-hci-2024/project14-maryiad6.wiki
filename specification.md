# Спецификация проекта блоа о культуре Беларуси и Китая

## Функциональные требования

Функциональные требования представлены в виде `Use Case` диаграммы и сценария одного из вариантов исопльзования.

### Use Case диаграмма

Пример функциональных требований в виде диаграммы:

<details>
  <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
@startuml
left to right direction
actor "blogger" as bl
actor "viewer" as vw

rectangle  Blog {
  usecase "View   Article" as UC1
  usecase "Posting Article" as UC2
  usecase "Create Article" as UC3
  usecase "Edit Article" as UC4
  usecase "Delete Article" as UC5
  usecase "Publish Article" as UC6
  usecase "Login" as UC7
  usecase "Manage Comments" as UC8
  usecase "Login Failure" as UC9
  usecase "Manage Profile" as UC10
  usecase "Create Profile" as UC11
  usecase "Edit Profile" as UC12
  usecase "Delete Profile" as UC13
}


bl --> UC2
vw --> UC1
bl --> UC8
bl --> UC10
vw <|-- bl



UC2 <|-- UC3
UC2 <|-- UC4
UC2 <|-- UC5
UC2 <|-- UC6

UC10 <|-- UC11
UC10 <|-- UC12
UC10 <|-- UC13

UC2 .> UC7 : include
UC10 .> UC7 : include

UC9 .> UC7 : extends

@enduml
```
</details>

![](specification.png)

### Сценарий "Добавить статью"