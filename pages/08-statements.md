---
title: "08 - Statements"
prev: "07-statements"
next: "09-functions"
---

# 08 - Statements (2/2)

In the last chapter, we looked into some types of statements. This chapter
continues with iteration statements, also commonly called "loops". These
statements have in common with the selection statements (`if`, `switch`) we have
seen previously that they also [branch](07-statements.html#branching) the execution flow.

## Iteration statements
### while statements

The `while` statement is also similar to the `if` statement. It also has a
condition expression (in parentheses right after the `while` keyword), and a
body statement.

The difference is that with a `while`, the body statement is executed as long as
the condition expression is true, in a loop.

This means that if the condition is always `true`, we get an infinite loop, from
which the program would never escape. In some cases (made more rare with
C++26), such loops are a contract violation: Undefined Behaviour, which means
that anything can happen, including crashing the program immediately. This is
undesirable, so whenever we use an iteration statement, we will have to be
careful about the stopping condition for that loop.

```playground: while loop
id: while-loop
height: 180
boilerplate_before: |
  #include <iostream>
  int main()
  {
boilerplate_after: |
  std::cout << i << std::endl;
  }
default_code: |
  int i{1};

  while(i < 42)
  {
    i += i * 2;
  }
```

- On the first iteration, `i` is `1`, which is less than `42`, so we execute the
body statement. The expression statement inside the compound statement will add
`i * 2` (2) to `i` (`1`), so now, `i` is `3`.
- On the second iteration, `i` is now `3`, which is still less than `42`, so the
  body is executed again. `i += i * 2` adds `6` to `3`, making `9`.
- `i` is `9`, `9 < 42` is `true`, so we execute the body statement once more.
  `i` becomes `9` + `18`: `27`.
- `27` is less than `42` still, so we execute the body statement again. `i`
  becomes `27` + `54`: `81`.
- This time, `81` is greater than `42`. `i < 42` is `false`, so we skip the body
  statement, and continue the execution.

What would happen if `i` was initialised to `0` instead of `1`?

### do-while statements

The `while` statement starts with testing the condition expression. Sometimes,
we want to do something, and then decide if we should do it again: have the test
on the condition expression happen after executing the body statement. This is
what the `do-while` statement offers.

Suppose we want to count the number of digits (in base 10) of a number. We will
do that by dividing the number by 10 (integer division) until nothing is left.

Let's look at how we could implement this with a `while`, and why we would
likely prefer using a do-while statement instead.


```playground: while isolate digits
id: while-isolate-digits
height: 250
boilerplate_before: |
  #include <iostream>
  int main()
  {
boilerplate_after: |
  std::cout << numDigits << std::endl;
  }
default_code: |
  int number{3132979};
  int numDigits{0};

  while(number != 0)
  {
    ++numDigits;
    number /= 10;
  } 
```

Good, that works. Right? Try replacing the initialization value of `number` with
other values. Do you see a problem?

What happens if `number` is initialized to `0`?

We then find that `number` has `0` digit, because the test at the start of the
loop is `false` from the start. That's not good.

Initializing `numDigits` to `1` instead of `0` is not a satisfying solution
either: it would only be correct when `number` is `0`, but it would be wrong for
all other values. Go ahead and test it in the snipet above.

A number can never have less than `1` digit, so we would like to enter the body
of the loop regardless of the value of `number`. We can achieve that by using a
do-while instead of a while:

```playground: do while isolate digits
id: do-while-isolate-digits
height: 250
boilerplate_before: |
  #include <iostream>
  int main()
  {
boilerplate_after: |
  std::cout << numDigits << std::endl;
  }
default_code: |
  int number{0};
  int numDigits{0};

  do
  {
    ++numDigits;
    number /= 10;
  } 
  while(number != 0);

```

### for statement

One of the most popular kind of loop is the `for` loop. There are two kind of
`for` loops: the traditional for loop, and the ranged-based for loop.

#### Traditional for loop

The traditional for loop has 4 parts:
- An initialisation statement.
- A condition (as for the `while`).
- An iteration expression.
- And the loop body.

```playground: for loop 
id: for-loop
height: 250
boilerplate_before: |
  #include <iostream>
  int main()
  {
boilerplate_after: |
  std::cout << factorial << std::endl;
  }
default_code: |
  int number{5};
  int factorial{1};

  for (int i{1}; i <= number; ++i)
  {
    factorial *= i;
  }
```


### break and continue

#### break

We already mentioned the keyword `break` when presenting the `switch` statement,
but it can be used with all iteration statements.

In a loop, it "breaks" out of the loop.

```playground: break loop
id: break-loop
height: 340
boilerplate_before: |
  #include <iostream>
  int main()
  {
boilerplate_after: |
  std::cout << indexOfSeven << std::endl;
  }
default_code: |
  int number{17340729};
  int indexOfSeven{-1};
  int currentIndex{1};

  while(number > 0)
  {
    if(number % 10 == 7)
    {
      indexOfSeven = currentIndex;
      break;
    }
    number /= 10;
    ++currentIndex;
  }
```



### break and continue

#### break

We already mentioned the keyword `break` when presenting the `switch` statement,
but it can be used with all iteration statements.

In a loop, it "breaks" out of the loop.

```playground: break loop
id: break-loop
height: 340
boilerplate_before: |
  #include <iostream>
  int main()
  {
boilerplate_after: |
  std::cout << indexOfSeven << std::endl;
  }
default_code: |
  int number{17340729};
  int indexOfSeven{-1};
  int currentIndex{1};

  while(number > 0)
  {
    if(number % 10 == 7)
    {
      indexOfSeven = currentIndex;
      break;
    }
    number /= 10;
    ++currentIndex;
  }
```

The code above looks for first (right-most) position digit `7` appears in the
number `number`, and sets `indexOfSeven` to the index of that digit in the
number, where `1` is the right-most digit, `2` the second to last, etc.

- The main idea is to check each digit in order, from the right-most to the
  left-most.
- To do that, we will check the right-most digit, and if it is not a `7`, we
  will discard it, by dividing the number by `10`.
- To check the right-most digit, we will extract it. We do that by using the `%`
  modulo operation, which gives us the remainder of a Euclidian division. In
  this case we take the remainder of the division by `10`. It is "what is lost
  when we divide the number by ten". So `number % 10` gives us the right-most
  digit of `number`.
- So if we read the code from top to bottom:
  - We initialise `indexOfSeven` to `-1` which will be our code for "There is no
    digit `7` in `number`".
  - We initialise the `currentIndex` which will be the index of the digit we
    will consider next.
  - As long as (`while`) we have not exhausted all the digits of `number`:
    - If the right-most digit is `7`:
      - Set `indexOfSeven` to that index.
      - And jump out of the loop to stop.
    - Then, we discard the right-most number.
    - Increment `currentIndex` as we are now ready to consider the next digit.

Note that if we didn't `break` out of the loop, we could encounter another `7`
in the number, and change `indexOfSeven` again. You can try it. The code would
no longer find the right-most position of the digit `7` in the number, but the
left-most instead.

#### continue

`continue` is used with iteration statements (it can **not** be used in a
`switch` statement). Instead of breaking out of the loop, it jumps to the next
condition check of the loop.

Suppose we have run the previous program (the one that finds the index of the
right-most digit `7` in a number) over a collection of numbers, and we now want
to find the average of these indices: on average what is the index of the
right-most occurrence of the digit `7` in a collection of numbers.

```playground: continue loop
id: continue-loop
height: 360
boilerplate_before: |
  #include <iostream>
  int main()
  {
boilerplate_after: |
  std::cout << reversed << std::endl;
  }
default_code: |
  std::array<int, 8> numbers{327, 128, 1703, 20859, 7538, 3773, 7983, 382};
  std::array<int, 8> indices{1, -1, 3, -1, 4, 2, 4, -1};

  float indicesSum{0.0f};
  int numberOfIndices{0};

  while (number > 0)
  {
    if(indice
  }
```


