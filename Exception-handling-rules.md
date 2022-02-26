1) Необходимо конкретизировать исключения.
2) Необходимо обрабатывать исключения.   

Недопустимо написание подобного кода:
```c#
private void Initialize()
  {
    try
    {
      //do something/
    }
    catch(){ }
  }
```
Код после форматирования:
```c#
private void Initialize()
  {
    try
    {
      //do something/
    }
    catch(StackOverflowException ex)
    {
      string exceptionNote = ex.ToString();
      logger.log(exceptionNote);
    }
    catch(NullReferenceException ex)
    {
      //do something.
    }
  }
```
3) Если мы не знаем, какое конкретно исключение обрабатывать, то допустимо использование ```catch(Exception)```.
4) Необходимо отлавливать принудительно выброшенные исключения.   
```throw new Exception()``` т.д.
