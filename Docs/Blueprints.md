# Архитектура Unreal Engine 5

Карта [L_Sector04](../Content/Pogonya/Maps/L_Sector04.umap) использует игровой режим проекта. Семь игровых классов находятся в [Content/Pogonya/Blueprints](../Content/Pogonya/Blueprints). В редакторе откройте **Content Drawer → Pogonya → Blueprints → My Blueprint → Graphs**.

## Схема связей

```mermaid
flowchart LR
    Controller["BP_PogonyaController"] -->|Запрос перезапуска| Mode["BP_PogonyaGameMode"]
    Mode -->|Роли, старт раунда, жизни| Character["BP_PogonyaCharacter"]
    Mode -->|Таймер и результат| State["BP_PogonyaGameState"]
    Character -->|Подбор через GraphInteract| Pickup["BP_PogonyaPickup"]
    Character -->|Ключ открывает выход| State
    State -->|bGateOpen| Gate["BP_PogonyaGate"]
    Character -->|Роль и Lives| HUD["BP_PogonyaHUD"]
    State -->|Время и число спасшихся| HUD
```

## Предметы, ворота и побег

`BP_PogonyaPickup` использует `bKey`, чтобы выбрать ключ или палку. По E серверное событие `GraphInteract` проверяет роль, доступность предмета и расстояние. Ключ выставляет `bGateOpen`, а `BP_PogonyaGate` плавно меняет относительные позиции створок. После открытия любой беглец может выйти по E.

![GraphInteract и проверка условий открытия ворот](Images/pickups-and-escape.jpg)

## Урон и три жизни

`StartRound` задаёт `Lives = 3`. `GraphAttack` проверяет наличие палки, дистанцию, направление, задержку между взмахами и преграды. Подтверждённое попадание вызывает `GraphReceiveHit`. При нуле жизней беглец выбывает, а ключ при наличии возвращается на карту.

![GraphReceiveHit и уменьшение числа жизней](Images/lives-graph.jpg)

## HUD и стартовое меню

`BP_PogonyaHUD` показывает роль, цель и жизни персонажа, а также таймер и число спасшихся из GameState. Стартовое меню выполнено на Slate в [PogonyaGameViewportClient.cpp](../Source/Pogonya/PogonyaGameViewportClient.cpp). При показе меню ввод направляется интерфейсу. Кнопка «Играть» снимает паузу и возвращает управление, «Управление» открывает подсказки, «Выход» завершает игру.

| Стартовое меню | HUD в раунде |
| --- | --- |
| ![Главное меню в режиме Play](Images/main-menu.jpg) | ![Интерфейс беглеца и оставшиеся жизни](Images/runner-hud.jpg) |

## Проверка на защите

1. Запустить одиночную игру и показать меню.
2. Показать HUD после назначения роли.
3. За беглеца подобрать ключ, открыть ворота и выйти по E. Проверить счётчик спасшихся.
4. Нажать R и показать сброс состояния раунда.

**Статус требований.** Текущая игра хранит ключ и палку в признаках персонажа, а `GraphInteract` берёт первый подходящий предмет в пределах дистанции. Инвентарь на массиве, оба лабораторных метода поиска и сортировка не отмечены как интегрированные. Отдельная механика, воспроизведённая из Content Examples, пока не задокументирована.

[Назад к README](../README.md)
