## 1: Start comments off with a space

Example:
```cpp
// This is a comment that is following the convention
//This is a comment that isn't following the convention
```

***
  
## 2: Private access modifier is IMPLICIT

Example:
```cpp
private string Name; // incorrect
string Name; // correct
```

***

## 3: Attributes have to be above the declaration

Example:
```cpp
// correct:
[SerializeField]
int health;

// correct:
[Flags]
enum AttackTypes { none, normal, heavy, special } 

// incorrect:
[SerializeField] string name;
```

***

## 4: If there's only ever one instance of some MonoBehaviour class, we use the singleton pattern and create a static reference to it set in it's Awake()

Example:
```cpp
class RoundManager : MonoBehaviour
{
    public static RoundManager reference;
    void Awake() => refer = this;
}
```

***

## 5: Variable names have to be typed out FULLY if either they're public or they're not self explanatory

Example:
```cpp
// not wrong
foreach(var c in Clients)
{
    c.Kill();
}

// wrong:
List<string> pfj; // we got no idea what this is
```

***

## 6: You may not use the `var` keyword for default types (`int`, `string`, `char`, `float`, `double`, etc.)

***

## 7: Backing fields of properties names' have to be prepended with an underscore and start with a non capital letter

Example:
```cpp

// correct:
float Health
{
    get => _health;
    set => _health = value;
} float _health;

// incorrect:
float Health
{
    get => Health2;
    set => Health2 = value;
}
float Health2

```

***

## 8: Avoid code duplication

Example:
```cpp
void Addition(int amount) { }
void Multiplication(int multiplier) { }
void Percentage(int number) { }

// incorrect:
List<Stat> stats = new();
foreach(Stat s in stats)
    Addition(4);
foreach(Stat s in stats)
    Multiplication(10);
foreach(Stat s in stats)
    Percentage(25);

// correct:
foreach(var e in new(Action, int)[]
{
    (Addition, 4),
    (Multiplication, 10)
    (Percentage, 25)
})
{
    foreach(Stat s in stats)
        e.Item1(e.Item2);
}
```

***

## 9: Open/closed principle  
  
Things have to be open to extension, closed to modification.  
If you've made some system, make it possible to add-on functionality without modifying the original code!

***

## 10: If modifying code, make sure it keeps its original functionality!