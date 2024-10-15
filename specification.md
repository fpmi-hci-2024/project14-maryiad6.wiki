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
actor "Food Critic" as fc
rectangle Restaurant {
  usecase "Eat Food" as UC1
  usecase "Pay for Food" as UC2
  usecase "Drink" as UC3
}
fc --> UC1
fc --> UC2
fc --> UC3
@enduml
```
</details>

![](specification.png)

### Сценарий "Добавить статью"