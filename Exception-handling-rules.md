### 1. Необходимо конкретизировать исключения.
Использование ```catch(Exception)``` допустимо, если мы не знаем, какое конкретно исключение обрабатывать. 
### 2. Необходимо обрабатывать исключения.   
<details>
<summary>Недопустимо написание подобного кода.</summary>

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
</details>

<details>
<summary>Переработанный код.</summary>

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
</details>

### 3. Необходимо отлавливать принудительно выброшенные исключения.   
```throw new Exception()``` т.д.
