# Спецификация проекта блоа о культуре Беларуси и Китая

## Функциональные требования

Функциональные требования представлены в виде `Use Case` диаграммы и сценария одного из вариантов исопльзования.

### Use Case диаграмма

Пример функциональных в виде диаграммы:

<div hidden="hidden">
```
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
</div>

![](specification.png)]

![specification](https://github.com/user-attachments/assets/41a92d04-3a42-40ea-9165-824862746bd0)


![specification](https://github.com/user-attachments/assets/f79233b3-97d4-4144-8f8d-725a95c744f4)

### Сценарий "Добавить статью"