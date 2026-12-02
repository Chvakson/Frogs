# Frogs

Классическая головоломка с лягушками на WinForms: нужно развести лягушек, смотрящих в разные стороны, за минимальное число прыжков.

Прыжок — на соседний пустой «листок» или через одну лягушку. Есть подсчёт ходов, кнопка правил и новая игра; при победе открывается окно `Win`.

## Стек

- .NET 6 WinForms (`net6.0-windows`)
- `FrogsWinFormsApp.sln`

## Запуск

Только Windows:

```bash
dotnet run --project FrogsWinFormsApp/FrogsWinFormsApp.csproj
```
