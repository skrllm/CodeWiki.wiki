### 1. Каждый класс, структура, перечисление и т.д. должны находиться в отдельном файле.
### 2. Файл не должен превышать 500 строк.
### 3. Длинна строки не должна превышать 80-120 символов.
### 4. Перед каждым комментарием, документацией должна быть пустая строка.
### 5. Не должно быть более 1 отступа.
### 6. Объявление переменной в методе происходит перед тем местом, в котором она собирается использоваться.
### 7. Группирование логических фрагментов.
  - Логические фрагменты в методе должны быть разделены пустыми строками.  
  - Логический фрагмент не должен содержать пустых строк.
<details open>
<summary>Пример.</summary>

```c#
        /// <summary>
        /// Инициализирует экземпляр <see cref="WavePlayerViewModel"/>.
        /// </summary>
        public WavePlayerViewModel()
        {
            Player = new AudioStreamPlayer();
            Selection = new SelectionModel();

            WaveFormViewModel = new WaveFormViewModel(Selection);

            PlayCommand = new RelayCommand(Play, CanPlay);
            PauseCommand = new RelayCommand(Pause, CanPause);

            _adsEventBus = AdsEventBus.Instance;

            InitializeEventHandlers();
        }
```
</details>

### 8. Операции в теле (```if/else```, ```while``` и т.д) должны быть обернуты в фигурные скобки.  
Каждая скобка на отдельной строке.  
<details open>
<summary>Пример.</summary>

**До форматирования:**
```c#
if (_player.IsPlaying)
  _player.Pause();
```
**После форматирования:**  
```c#
if (_player.IsPlaying)
{
  _player.Pause();
}
```
</details>

### 9. В каждой строке не более 2 действий.  
<details open>
<summary>Пример.</summary>

**До форматирования:**
```c#
double pointYPosition = Points?.ToList().First(point => point.x == x).Y;
```  
**После форматирования:**  
```c#
Point searchedPoint = Points?.First(point => point.X == X);
double pointYPosition = searchedPoint.Y;
```
</details>

### 10. Передавать в параметры метода конкретный объект, а не результат другого метода.
### 11. Перед ```return``` должна находиться пустая строка.
### 12. Если после закрывающей скобки ```}``` идет код, то после нее должна находиться пустая строка.