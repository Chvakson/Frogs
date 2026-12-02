# Frogs

Головоломка с лягушками на WinForms: развести лягушек, смотрящих в разные стороны, за минимум прыжков.

## Демо

<p align="center">
  <img src="docs/demo.gif" alt="Геймплей Frogs" width="480" />
</p>

<p align="center">
  <img src="FrogsWinFormsApp/Resources/LeftFrog.png" alt="Лягушка влево" height="72" />
  <img src="FrogsWinFormsApp/Resources/Empty.png" alt="Пустой листок" height="72" />
  <img src="FrogsWinFormsApp/Resources/RightFrog.png" alt="Лягушка вправо" height="72" />
  &nbsp;
  <img src="FrogsWinFormsApp/Resources/Win.png" alt="Экран победы" height="72" />
</p>

## Правила

- прыжок на соседний пустой «листок» или через одну лягушку;
- счётчик ходов, кнопка правил, новая игра;
- победа → окно `Win`.

## Стек

- .NET 6 WinForms (`net6.0-windows`)
- `FrogsWinFormsApp.sln`

## Запуск

Только Windows:

```bash
dotnet run --project FrogsWinFormsApp/FrogsWinFormsApp.csproj
```
