### 1. Методы должны насчитывать не более 40 строк.
### 2. Метод должен выполнять только одну операцию.  
Метод, выполняющий одну операцию, невозможно разделить на логические секции.
### 3. Содержимое метода должно находиться на одном уровне абстракций.  
<details open>
<summary>Пример метода, который выполняет операции на разных уровнях абстракций.</summary> 

```c# 
        /// <summary>
        /// Загружает тексты.
        /// </summary>
        protected override void LoadTexts()
        {
            ///Инициализация объектов.
            ResourceLoader resourceLoader = ResourceLoader.GetForCurrentView();
            
            //Инициализация строк.
            string conditions = resourceLoader.GetString("offerConditionsUid");
            InappProduct saleProduct = _appManager.GetInappProduct(ProductType.OneMonthSale);
            string saleProductPriceString = saleProduct.PriceString;
            
            //Обновление UI.
            Conditions = string.Format(conditions, saleProduct.PriceString);
        }
```
</details>

### 4. Чем меньше аргументов содержит метод, тем лучше.  
Следует избегать 3-х и более аргументов.
### 5. Если метод принимает аргумент типа ```bool```, то стоит проверить - выполняет ли метод одну задачу.  
Если нет, то метод стоит разбить на несколько методов.
### 6. Стоит избегать выходных аргументов типа ```out```.
### 7. Метод должен либо что-то делать, либо отвечать на какой-либо вопрос.
### 8. Обработка ```Try/catch``` должна происходить в отдельном методе.  
Если метод обрабатывает ошибки, то внутри него до и после блока ```try/catch``` не должно быть кода.
### 9. Следует избегать оператора ```goto```.