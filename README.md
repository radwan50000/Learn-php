
# 🧠 Common PHP Commands for Arrays and Objects (Associative Arrays)

## 🔹 1. Arrays

### ➤ `array()` or `[]`
Create a new array.
```php
$fruits = array("apple", "banana", "cherry");
// or
$fruits = ["apple", "banana", "cherry"];
```

### ➤ `count($array)`
Returns the number of elements in an array.
```php
echo count($fruits); // 3
```

### ➤ `array_push($array, $value1, $value2, ...)`
Adds one or more elements to the end of an array.
```php
array_push($fruits, "orange");
```

### ➤ `array_pop($array)`
Removes the last element of an array.
```php
array_pop($fruits);
```

### ➤ `array_shift($array)`
Removes the first element of an array.
```php
array_shift($fruits);
```

### ➤ `array_unshift($array, $value)`
Adds one or more elements to the beginning of an array.
```php
array_unshift($fruits, "mango");
```

### ➤ `in_array($value, $array)`
Checks if a value exists in an array.
```php
if (in_array("banana", $fruits)) echo "Found!";
```

### ➤ `array_merge($array1, $array2)`
Merges two or more arrays.
```php
$combined = array_merge($fruits, ["kiwi", "pear"]);
```

### ➤ `array_keys($array)` / `array_values($array)`
Get all keys or all values from an associative array.
```php
$person = ["name" => "Ali", "age" => 25];
$keys = array_keys($person);   // ["name", "age"]
$values = array_values($person); // ["Ali", 25]
```

### ➤ `sort($array)` / `asort($array)` / `ksort($array)`
Sorts arrays (by value or key).
```php
sort($fruits);     // normal array
asort($person);    // associative array (by value)
ksort($person);    // associative array (by key)
```

### ➤ `foreach ($array as $key => $value)`
Loops through arrays.
```php
foreach ($person as $key => $value) {
    echo "$key: $value";
}
```

---

## 🔹 2. Associative Arrays (Key-Value)

### ➤ Example:
```php
$user = [
    "name" => "Muhammed",
    "age" => 22,
    "country" => "Egypt"
];
```

### ➤ Access element by key
```php
echo $user["name"];
```

### ➤ Add new element
```php
$user["email"] = "test@example.com";
```

### ➤ Check if key exists
```php
if (array_key_exists("age", $user)) echo "Key exists!";
```

### ➤ Remove element
```php
unset($user["country"]);
```

---

## 🔹 3. Objects in PHP

### ➤ Define a class
```php
class Car {
    public $brand;
    public $color;

    function __construct($brand, $color) {
        $this->brand = $brand;
        $this->color = $color;
    }

    function message() {
        return "This car is a $this->color $this->brand.";
    }
}
```

### ➤ Create an object
```php
$myCar = new Car("Toyota", "red");
echo $myCar->message();
```

### ➤ Access / modify properties
```php
echo $myCar->brand;
$myCar->color = "blue";
```

### ➤ Check object type
```php
if ($myCar instanceof Car) echo "Yes, it's a Car!";
```

---

## 🧾 Summary Table

| Command | Description |
|----------|--------------|
| `array()` / `[]` | Create array |
| `count()` | Count elements |
| `array_push()` / `array_pop()` | Add/remove last element |
| `array_shift()` / `array_unshift()` | Remove/add first element |
| `in_array()` | Check value exists |
| `array_merge()` | Merge arrays |
| `array_keys()` / `array_values()` | Get keys/values |
| `sort()` / `asort()` / `ksort()` | Sort arrays |
| `foreach` | Loop through array |
| `array_key_exists()` | Check if key exists |
| `unset()` | Delete element |
| `class`, `new` | Define / create object |
| `$this->` | Access object property |
| `instanceof` | Check object type |

---

💡 **Tip:** Arrays are best for grouped data; objects are best for structured data with behavior (methods).
