# JAVASCRIPT BEGINNER EXERCISES

## A2: String Methods

### Question
Declare a string and display its length, uppercase
form, first character and last character.

### Answer
```javascript
let name = "aline";

console.log(name.length, name.toUpperCase(), name[0], name.at(-1));
```

### Output
```text
5 ALINE a e
```

---

## B3: Ternary Operator

### Question
Use a ternary operator to check whether a person
is an Adult or a Minor.

### Answer
```javascript
let age = 17;

let result = age >= 18 ? "Adult" : "Minor";

console.log(result);
```

### Output
```text
Minor
```

---

## C3: Multiplication Table

### Question
Display the multiplication table of 7 from 1 to 10
using a for loop and template literals.

### Answer
```javascript
for (let i = 1; i <= 10; i++) {
    console.log(`7 x ${i} = ${7 * i}`);
}
```

### Output
```text
7 x 1 = 7
7 x 2 = 14
7 x 3 = 21
7 x 4 = 28
7 x 5 = 35
7 x 6 = 42
7 x 7 = 49
7 x 8 = 56
7 x 9 = 63
7 x 10 = 70
```