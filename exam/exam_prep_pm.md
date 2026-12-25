# Экзаменационная шпаргалка: Разработка ПМ (C#, ООП, WPF / WinForms)

---

## Часть 1. Теоретические вопросы (1–30)

### 1. Концепция классов в ООП. Отличие классов от объектов

* **Класс** — это чертёж/шаблон (бумажная инструкция), описывающий состояние (поля, свойства) и поведение (методы). При объявлении класса память под экземпляр не выделяется.
* **Объект (экземпляр)** — конкретная сущность, созданная по шаблону класса в куче (`new`), со своим набором значений полей.
* *Нюанс:* статические (`static`) члены принадлежат самому классу и вызываются без создания объекта.

```csharp
class Student { public string Name; }
var s1 = new Student { Name = "Иван" }; // объект №1
var s2 = new Student { Name = "Аня" };  // объект №2
```

### 2. Определение инкапсуляции в ООП. Примеры использования

* **Инкапсуляция** — скрытие внутреннего состояния объекта и предоставление доступа к нему только через контролируемый интерфейс (свойства, методы, модификаторы доступа `private`, `protected`, `internal`, `public`).
* **Зачем:** защита от некорректных данных и возможность менять внутреннюю реализацию без поломки остального кода.

```csharp
class BankAccount
{
    private decimal _balance;
    public decimal Balance => _balance;

    public void Deposit(decimal amount)
    {
        if (amount > 0) _balance += amount;
    }
}
```

### 3. Определение наследования в ООП. Примеры использования

* **Наследование** — механизм создания нового класса (наследника) на базе существующего (базового) для переиспользования кода и построения иерархий (отношение «является»).
* В C# поддерживается только **одиночное** наследование классов.

```csharp
class Animal { public void Eat() => Console.WriteLine("Ем"); }
class Cat : Animal { public void Meow() => Console.WriteLine("Мяу"); }
```

### 4. Определение полиморфизма в ООП. Примеры реализации

* **Полиморфизм** — способность объектов с одинаковым интерфейсом вести себя по-разному.
* **Виды в C#:**
  * *Статический (компиляции):* перегрузка методов, дженерики.
  * *Динамический (выполнения):* ключевые слова `virtual` / `override` через ссылки на базовый класс или интерфейс.

```csharp
class Shape { public virtual double Area() => 0; }
class Square : Shape
{
    public double Side;
    public override double Area() => Side * Side;
}
```

### 5. Интерфейсы. Пример реализации. Отличия от абстрактных классов

* **Интерфейс (`interface`)** — формальный контракт, задающий *что* класс обязан уметь.
* **Абстрактный класс (`abstract class`)** — частично готовая база с полями, конструктором и возможными готовыми методами + `abstract`-методами без реализации.

| Критерий | Интерфейс | Абстрактный класс |
| :--- | :--- | :--- |
| Множественность | Класс реализует **несколько** интерфейсов | Наследовать можно только **один** класс |
| Поля и конструкторы | Нет состояния экземпляра (фокус на контракте) | Да, может иметь поля и конструкторы |
| Назначение | Задать общий контракт для разных иерархий | Вынести общий код для родственных классов |

```csharp
interface IFlyable { void Fly(); }
class Bird : IFlyable { public void Fly() => Console.WriteLine("Лечу!"); }
```

### 6. Делегаты. Применение делегатов

* **Делегат** — типобезопасная ссылка (обёртка) на метод с заданной сигнатурой. Простыми словами: переменная, в которой хранится не число, а действие (метод).
* **Применение:** передача логики как параметра, коллбэки, основа событий (`event`), встроенные делегаты `Action`, `Func`, `Predicate`.
* Поддерживает многоадресность (цепочка вызовов через `+=` и `-=`).

```csharp
delegate int MathOp(int a, int b);
MathOp op = (x, y) => x + y;
int result = op(2, 3); // 5
```

### 7. Перегрузка методов. Реализация перегрузки

* **Перегрузка** — создание в одном классе нескольких методов с **одинаковым именем**, но разными параметрами (количеством, типами или порядком).
* Возвращаемый тип сам по себе перегрузку не образует.

```csharp
int Add(int a, int b) => a + b;
double Add(double a, double b) => a + b;
int Add(int a, int b, int c) => a + b + c;
```

### 8. Коллекции. Примеры коллекций

* **Массив** имеет фиксированную длину. **Коллекции** (`System.Collections.Generic`) позволяют динамически менять размер и предоставляют удобные структуры данных:
  * `List<T>` — динамический массив.
  * `Dictionary<TKey, TValue>` — хранение пар «ключ — значение».
  * `Queue<T>` — очередь (FIFO: первый пришёл — первый ушёл).
  * `Stack<T>` — стек (LIFO: последний пришёл — первый ушёл).
  * `HashSet<T>` — множество уникальных элементов.

### 9. События. Примеры использования. Связь с делегатами

* **Событие (`event`)** — обёртка над делегатом, ограничивающая доступ снаружи класса: внешние классы могут только подписаться (`+=`) или отписаться (`-=`), но не могут затереть список подписчиков (`=`) или вызвать событие.
* При срабатывании подписчикам приходит **вызов их метода-обработчика** вместе с переданными аргументами (например, `sender` и `e`).
* **Зачем:** слабая связность кода (UI-клики, уведомления о прогрессе загрузки, игровые события).

```csharp
class Downloader
{
    public event Action<string>? Completed;
    public void Finish() => Completed?.Invoke("report.pdf");
}
```

### 10. Универсальные шаблоны (Дженерики). Применение дженериков

* **Дженерики (`<T>`)** — параметризация классов, интерфейсов и методов типом данных.
* **Преимущества:** типобезопасность на этапе компиляции, отсутствие `boxing`/`unboxing` для значимых типов, избавление от дублирования кода.

```csharp
class Box<T> { public T Value { get; set; } }
var intBox = new Box<int> { Value = 42 };
```

### 11. Анонимные методы. Лямбда-выражения

* Способы описать безымянную функцию прямо в месте использования (для делегатов и LINQ).
* **Анонимный метод (устаревший стиль):** `delegate(int x) { return x * 2; }`
* **Лямбда-выражение (современный стиль):** `x => x * 2`

### 12. Технология WPF. Отличия от Windows Forms

| Критерий | WinForms | WPF |
| :--- | :--- | :--- |
| Описание интерфейса | Код C# / визуальный дизайнер | Декларативный **XAML** + code-behind |
| Отрисовка | GDI+ / классические Win32-контролы | DirectX, векторная графика, аппаратное ускорение |
| Стили и шаблоны | Ограниченные | Гибкие (`Style`, `ControlTemplate`, триггеры) |
| Привязка данных | Базовая | Мощная (`DataBinding`, MVVM) |

### 13. Архитектура WPF. Язык XAML. Основные компоненты

* **XAML** — язык разметки на основе XML для описания UI, ресурсов и привязок.
* **Основные компоненты архитектуры:** визуальное (`VisualTree`) и логическое (`LogicalTree`) деревья, свойства зависимости (`DependencyProperty`), маршрутизируемые события (`RoutedEvent`), `Dispatcher` (UI-поток).

### 14. Элементы управления (контролы) в WPF/WinForms

* Визуальные компоненты взаимодействия с пользователем: `Button`, `TextBox`, `Label` / `TextBlock`, `CheckBox`, `RadioButton`, `ComboBox`, `ListView`, `DataGrid`.
* В WPF контролы — это контейнеры содержимого (в `Button` можно поместить не только текст, но и картинку или панель).

### 15. Обработка событий в WPF/WinForms. Примеры реализации

* В WinForms подписка идёт через `+=` или дизайнер. В WPF — через XAML (`Click="Btn_Click"`) или код.
* В WPF события **маршрутизируемые**: *Tunneling* (`Preview*` — сверху вниз), *Bubbling* (снизу вверх), *Direct* (на самом элементе).

```csharp
button.Click += (sender, e) => MessageBox.Show("Нажата кнопка!");
```

### 16. Что такое стили и шаблоны в WPF/WinForms?

* **Стиль (`Style`)** — переиспользуемый набор значений свойств (шрифт, отступы, цвета).
* **Шаблон (`ControlTemplate` / `DataTemplate`)** — переопределяет *саму визуальную структуру* элемента управления или карточки объекта данных.
* В WinForms полноценной системы шаблонов нет.

### 17. Привязка базы данных к проекту. Библиотека ADO.NET

* **ADO.NET** — набор классов для взаимодействия с реляционными БД:
  * `SqlConnection` — подключение к БД.
  * `SqlCommand` — выполнение SQL-запросов.
  * `SqlDataReader` — быстрое потоковое чтение данных («только вперёд»).
  * `SqlDataAdapter` / `DataTable` / `DataSet` — работа с таблицами в отключённом режиме (кэш в памяти).

```csharp
using var conn = new SqlConnection(connString);
conn.Open();
using var cmd = new SqlCommand("SELECT Id, Name FROM Students", conn);
using var reader = cmd.ExecuteReader();
while (reader.Read()) { /* чтение строк */ }
```

### 18. Привязка данных (Data Binding). Основные преимущества

* **Data Binding** — автоматическая синхронизация данных между источником (модель, `ViewModel`) и интерфейсом.
* **Режимы в WPF:** `OneWay`, `TwoWay`, `OneTime`, `OneWayToSource`.
* **Плюсы:** меньше шаблонного кода; при использовании `INotifyPropertyChanged` и `ObservableCollection<T>` интерфейс обновляется автоматически.

```xml
<TextBox Text="{Binding UserName, UpdateSourceTrigger=PropertyChanged}"/>
```

### 19. Многооконные приложения в WPF/WinForms

* Создаётся отдельный класс окна (`Window` в WPF, `Form` в WinForms).
* `Show()` — открывает **немодальное** окно (можно переключаться между окнами).
* `ShowDialog()` — открывает **модальное** окно (работа с главным окном блокируется до закрытия диалога).

### 20. Многостраничные приложения. Элемент `Frame`

* В WPF внутри одного окна размещается `Frame`, а содержимое меняется через классы `Page`: `MainFrame.Navigate(new SettingsPage());`
* `NavigationService` автоматически ведёт историю переходов («Назад» / «Вперёд»). В WinForms аналог обычно делают через подмену `UserControl` внутри `Panel` или `TabControl`.

### 21. Компоновка объектов: `Grid`, `StackPanel`, `WrapPanel`

* **`Grid`** — сетка из строк и столбцов (`RowDefinition`, `ColumnDefinition`).
* **`StackPanel`** — выстраивает элементы в одну линию (вертикально или горизонтально) без переноса.
* **`WrapPanel`** — выстраивает элементы подряд и автоматически переносит на новую строку/столбец, если заканчивается место.

### 22. `DataGrid`. Использование в программе

* Табличный контрол для отображения и редактирования коллекций объектов (в WinForms называется `DataGridView`).
* В WPF источник задаётся через `ItemsSource`; столбцы можно генерировать автоматически (`AutoGenerateColumns="True"`) или описывать вручную (`DataGridTextColumn`, `DataGridTemplateColumn`).

### 23. Стили в WPF. Настройка стиля с помощью XAML

```xml
<Window.Resources>
    <Style x:Key="PrimaryBtn" TargetType="Button">
        <Setter Property="Padding" Value="12,6"/>
        <Setter Property="FontWeight" Value="Bold"/>
    </Style>
</Window.Resources>
<Button Style="{StaticResource PrimaryBtn}" Content="Сохранить"/>
```

### 24. Элемент управления `CheckBox`

* Независимый переключатель (флажок). Можно выбрать сколько угодно вариантов одновременно.
* В WinForms свойство `Checked` (`bool`), в WPF — `IsChecked` (`bool?`: `true`, `false`, `null`).

### 25. Элемент управления `RadioButton` и группировка

* Позволяет выбрать **только один** вариант из группы.
* **Группировка:** в WinForms — общим контейнером (`GroupBox`, `Panel`); в WPF — общим родителем или явным свойством `GroupName`.

### 26. Элемент управления `ListView`. Отображение пользовательских объектов

* Список элементов. Для отображения объектов (например, `Student`) в WPF используют `DataTemplate` или `GridView` с привязкой `DisplayMemberBinding="{Binding Name}"`.

### 27. Элемент управления `ComboBox`

* Выпадающий список для выбора одного значения из перечня (экономит место на форме). Основные свойства: `ItemsSource` / `Items`, `SelectedItem`, `SelectedIndex`, `DisplayMemberPath`.

### 28. Ресурсы в WPF/WinForms

* Централизованное хранение переиспользуемых объектов (цвета, кисти, стили, шаблоны, строки, иконки).
* **Области видимости в WPF:** `Application.Resources`, `Window.Resources`, `FrameworkElement.Resources`.
* **`StaticResource`** — загружается один раз при старте XAML.
* **`DynamicResource`** — обновляется динамически при изменении ресурса (например, при смене темы).

### 29. Внешние библиотеки и диспетчер пакетов NuGet

* **NuGet** — официальный менеджер пакетов для .NET. Позволяет подключать готовые библиотеки (работа с JSON, БД, логирование, UI), автоматически отслеживая версии и зависимости.
* Управление: UI Visual Studio, консоль диспетчера пакетов или CLI (`dotnet add package <ИмяПакета>`).

### 30. Шаблоны проектирования. Назначение, виды и пример («Строитель»)

* **Паттерны проектирования** — проверенные типовые решения частых архитектурных задач.
* **Виды (GoF):** *порождающие* (`Singleton`, `Builder`, `Factory Method`), *структурные* (`Adapter`, `Decorator`), *поведенческие* (`Observer`, `Strategy`). Архитектурные для UI: `MVC`, `MVP`, `MVVM`.

**Пример реализации шаблона «Строитель» (Builder):**

```csharp
public class SqlQuery
{
    public string Select { get; set; } = "*";
    public string From { get; set; } = "";
    public string? Where { get; set; }

    public string BuildSql() =>
        $"SELECT {Select} FROM {From}" +
        (string.IsNullOrWhiteSpace(Where) ? "" : $" WHERE {Where}") + ";";
}

public class SqlQueryBuilder
{
    private readonly SqlQuery _query = new();

    public SqlQueryBuilder Select(string cols) { _query.Select = cols; return this; }
    public SqlQueryBuilder From(string table)  { _query.From = table;  return this; }
    public SqlQueryBuilder Where(string cond)  { _query.Where = cond;  return this; }
    public SqlQuery Build() => _query;
}

// Использование:
var sql = new SqlQueryBuilder()
    .Select("Id, Name")
    .From("Students")
    .Where("Age >= 18")
    .Build()
    .BuildSql();
```

---

## Часть 2. Практические задания на WinForms (1–12)

> *Примечание:* в проектах WinForms убедитесь, что подключено пространство имён `using System.Linq;`, а обработчики привязаны к событиям `Click` соответствующих кнопок.

### 1. Сумма нечётных чисел из массива

```csharp
private void btnCalcOddSum_Click(object sender, EventArgs e)
{
    int[] numbers = txtInput.Text
        .Split(',', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries)
        .Select(int.Parse)
        .ToArray();

    int oddSum = numbers.Where(x => Math.Abs(x % 2) == 1).Sum();
    txtResult.Text = oddSum.ToString();
}
```

### 2. Динамическое создание `TextBox`, `Button` или `Label` правее предыдущего

```csharp
private int _nextLeft = 10;

private void btnCreateControl_Click(object sender, EventArgs e)
{
    Control control;
    if (rbTextBox.Checked)
        control = new TextBox { Width = 100, Text = "Text" };
    else if (rbButton.Checked)
        control = new Button { Width = 90, Text = "Button" };
    else
        control = new Label { AutoSize = true, Text = "Label" };

    control.Top = 20;
    control.Left = _nextLeft;

    pnlContainer.Controls.Add(control);
    _nextLeft = control.Right + 10;
}
```

### 3. Поменять местами два слова в том же `TextBox`

```csharp
private void btnSwapWords_Click(object sender, EventArgs e)
{
    string[] parts = txtWord.Text.Split(' ', StringSplitOptions.RemoveEmptyEntries);
    if (parts.Length < 2)
    {
        MessageBox.Show("Введите строку из двух слов.");
        return;
    }

    txtWord.Text = $"{parts[1]} {parts[0]}";
}
```

### 4. Объединение двух массивов в третий `TextBox`

```csharp
private void btnMerge_Click(object sender, EventArgs e)
{
    int[] arr1 = ParseIntArray(txtArray1.Text);
    int[] arr2 = ParseIntArray(txtArray2.Text);

    int[] merged = arr1.Concat(arr2).ToArray();
    txtResult.Text = string.Join(", ", merged);
}

private static int[] ParseIntArray(string text) =>
    text.Split(new[] { ',', ' ', ';' }, StringSplitOptions.RemoveEmptyEntries)
        .Select(int.Parse)
        .ToArray();
```

### 5. Вставить символ `'b'` после каждого `'a'`

```csharp
private void btnInsertB_Click(object sender, EventArgs e)
{
    txtText.Text = txtText.Text.Replace("a", "ab");
}
```

### 6. Проверка строки на палиндром

```csharp
private void btnCheckPalindrome_Click(object sender, EventArgs e)
{
    string cleaned = new string(txtText.Text
        .Where(c => !char.IsWhiteSpace(c))
        .Select(char.ToLowerInvariant)
        .ToArray());

    string reversed = new string(cleaned.Reverse().ToArray());
    bool isPalindrome = cleaned.Length > 0 && cleaned == reversed;

    lblResult.Text = isPalindrome ? "Палиндром" : "Не палиндром";
}
```

### 7. Наибольшее количество подряд идущих пробелов

```csharp
private void btnMaxSpaces_Click(object sender, EventArgs e)
{
    int maxSpaces = 0, currentSpaces = 0;

    foreach (char c in txtText.Text)
    {
        if (c == ' ')
        {
            currentSpaces++;
            if (currentSpaces > maxSpaces) maxSpaces = currentSpaces;
        }
        else
        {
            currentSpaces = 0;
        }
    }

    txtResult.Text = maxSpaces.ToString();
}
```

### 8. Замена чисел `> n` на среднее арифметическое массива

```csharp
private readonly Random _rng8 = new();
private int[] _arr8 = Array.Empty<int>();

private void btnGenerate8_Click(object sender, EventArgs e)
{
    _arr8 = Enumerable.Range(0, 10).Select(_ => _rng8.Next(0, 100)).ToArray();
    txtArray.Text = string.Join(", ", _arr8);
}

private void btnReplace8_Click(object sender, EventArgs e)
{
    if (_arr8.Length == 0 || !double.TryParse(txtN.Text, out double n)) return;

    int avg = (int)Math.Round(_arr8.Average());
    _arr8 = _arr8.Select(x => x > n ? avg : x).ToArray();
    txtArray.Text = string.Join(", ", _arr8);
}
```

### 9. Случайная перестановка элементов массива

```csharp
private readonly Random _rng9 = new();
private int[] _arr9 = Array.Empty<int>();

private void btnGenerate9_Click(object sender, EventArgs e)
{
    _arr9 = Enumerable.Range(0, 10).Select(_ => _rng9.Next(1, 50)).ToArray();
    txtArray.Text = string.Join(", ", _arr9);
}

private void btnShuffle9_Click(object sender, EventArgs e)
{
    for (int i = _arr9.Length - 1; i > 0; i--)
    {
        int j = _rng9.Next(i + 1);
        (_arr9[i], _arr9[j]) = (_arr9[j], _arr9[i]);
    }

    txtArray.Text = string.Join(", ", _arr9);
}
```

### 10. Замена каждого элемента на среднее его и соседей

```csharp
private readonly Random _rng10 = new();
private double[] _arr10 = Array.Empty<double>();

private void btnGenerate10_Click(object sender, EventArgs e)
{
    if (!int.TryParse(txtSize.Text, out int size) || size <= 0) return;

    _arr10 = Enumerable.Range(0, size).Select(_ => (double)_rng10.Next(0, 20)).ToArray();
    txtArray.Text = string.Join(", ", _arr10);
}

private void btnSmooth10_Click(object sender, EventArgs e)
{
    if (_arr10.Length == 0) return;

    double[] result = new double[_arr10.Length];
    for (int i = 0; i < _arr10.Length; i++)
    {
        double sum = _arr10[i];
        int count = 1;
        if (i > 0) { sum += _arr10[i - 1]; count++; }
        if (i < _arr10.Length - 1) { sum += _arr10[i + 1]; count++; }
        result[i] = Math.Round(sum / count, 2);
    }

    _arr10 = result;
    txtArray.Text = string.Join(", ", _arr10);
}
```

### 11. Подсчёт количества слов, разделённых пробелами

```csharp
private void btnCountWords_Click(object sender, EventArgs e)
{
    int count = txtText.Text
        .Split(' ', StringSplitOptions.RemoveEmptyEntries)
        .Length;

    txtResult.Text = count.ToString();
}
```

### 12. Удаление чисел, повторяющихся более двух раз

```csharp
private readonly Random _rng12 = new();
private int[] _arr12 = Array.Empty<int>();

private void btnGenerate12_Click(object sender, EventArgs e)
{
    _arr12 = Enumerable.Range(0, 20).Select(_ => _rng12.Next(1, 7)).ToArray();
    txtArray.Text = string.Join(", ", _arr12);
}

private void btnRemoveFrequent_Click(object sender, EventArgs e)
{
    if (_arr12.Length == 0) return;

    var counts = _arr12
        .GroupBy(x => x)
        .ToDictionary(g => g.Key, g => g.Count());

    _arr12 = _arr12.Where(x => counts[x] <= 2).ToArray();
    txtArray.Text = string.Join(", ", _arr12);
}
```
