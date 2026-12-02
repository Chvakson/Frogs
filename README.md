# Frogs

Головоломка с лягушками на WinForms: развести лягушек, смотрящих в разные стороны, за минимум прыжков.

<p align="center">
  <img src="FrogsWinFormsApp/Resources/LeftFrog.png" alt="Лягушка влево" height="96" />
  <img src="FrogsWinFormsApp/Resources/Empty.png" alt="Пустой листок" height="96" />
  <img src="FrogsWinFormsApp/Resources/RightFrog.png" alt="Лягушка вправо" height="96" />
</p>

<p align="center">
  <img src="FrogsWinFormsApp/Resources/Win.png" alt="Экран победы" height="140" />
</p>

> Это спрайты из игры, не полный скриншот окна. Полный кадр UI можно добавить как `docs/screenshot.png`.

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
