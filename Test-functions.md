Goldfish includes many functions to test your code.

## Basic Structure

Every function in Goldfish is built mostly the same way:

```c++
Goldfish::function(TestDescription, TestResult, ExpectedResult);
```

and every function in Goldfish return an answer object. Wich contains an out string and a boolean if the test has passed

### Example

```c++
#include <Goldfish/libGoldfish.h>

int main() {
    Goldfish::toEqual("one plus one equals two: ", 1+1, 2).passed // passed = true
    Goldfish::toEqual("two plus one equals two: ", 2+1, 2).passed // passed = false
    return 0;
}
```

## Boolean Tests

### toBeTrue

toBeTrue checks if a result is true.

```c++
Goldfish::toBeTrue(TestDescription, TestResult);
```

### toBeFalse

toBeFalse checks if a result is false.

```c++
Goldfish::toBeFalse(TestDescription, TestResult);
```

## Number Tests

## String Tests

## Array Tests

## Pointer Tests