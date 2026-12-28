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

This means that if the condition always evaluates to `true`, we get an infinite
loop, from which the program would never escape. In some cases (loops with no
side effects before C++26, or, since C++26, only non-trivial loops with no side
effects), infinite loops are Undefined Behaviour, which means that anything can
happen, including crashing the program immediately. Besides, it means the
program never ends. This is undesirable, so whenever we use an iteration
statement, we will have to be careful about the stopping condition for that
loop.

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

Good, that works. Right? Try replacing the initialisation value of `number` with
other values. Do you see a problem?

What happens if `number` is initialised to `0`?

We then find that `number` has `0` digit, because the test at the start of the
loop is `false` from the start. That's not good.

Initialising `numDigits` to `1` instead of `0` is not a satisfying solution
either: it would only be correct when `number` is `0`, but it would be wrong for
all other values. Go ahead and test it in the snippet above.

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

Note that the do-while structure requires a semicolon `;` after the `while`.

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
height: 180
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

  for(int i{1}; i <= number; ++i)
  {
    factorial *= i;
  }
```

One reason this type of loop is so popular is that it separates clearly the
different parts of the iteration:
- The initialisation is executed once at the start of the loop. It tells what we
  do before starting on the loop (like initialising a counter).
- The condition is evaluated at the start of each iteration. It tells us whether
  we should execute the loop body for this iteration (for instance testing if a
  counter has reached a threshold).
- The loop body is executed every iteration as long as the condition is true. It
  is what the loop is about, what actual work it is meant to do.
- The iteration expression is executed at the end of every execution of the loop
  body. It is run as often as the loop body and could be made part of it, but
  serves a different purpose: it is what we should do between each iteration of
  the loop (such as incrementing a counter). It is optional and can be omitted.

We will see right after the range-based for loop why this sometimes matters.

#### Range-based for loop

`for` loops are often used to iterate (go over) every element of a collection
(for instance of an array). Doing this using a [traditional for
loop](#traditional-for-loop) sometimes leads to mistakes, because it requires to
make sure that we keep the number of iterations exactly the same as the number
of elements in the collection. If we get this wrong, we might miss an element,
or worse, try to access an element that doesn't exist. This is called an
"off-by-one" error and is famously one of the hardest things in programming.

```playground: array for loop 
id: array-for-loop
height: 180
boilerplate_before: |
  #include <array>
  #include <iostream>
  int main()
  {
boilerplate_after: |
  std::cout << sum << std::endl;
  }
default_code: |
  std::array<int, 4> numbers{0, 0, 0, 0};
  int sum{0};

  for(int i{0}; i <= 4; ++i)
  {
    sum += numbers[i];
  }
```

The code above should produce the result `0`, but instead will likely return a "random"
result. It is actually Undefined Behaviour, so anything could happen including
crashing there and then, although it is unlikely in this case. You might get
lucky and get `0`, but you could get any result. Whether this crashes instantly
or causes errors later, it is wrong and likely to cause trouble.

This problem arises because there is a mistake in this code: the condition in
the `for` loop should be `i < 4` instead of `i <= 4`. This is because we start
at index `0` and there are `4` elements, so we should access the elements at
indices `0`, `1`, `2`, and `3`. The element at index `4` is past our array, and
lands in likely uninitialised memory where there could be any value.

The range-based `for` loop helps with this in the cases where we want to go
exactly over every element of a collection. Instead of using a counter we have
to update, we give the range, and the compiler does the work, which reduces the
risks of doing something wrong.

```playground: array range for loop 
id: array-range-for-loop
height: 180
boilerplate_before: |
  #include <array>
  #include <iostream>
  int main()
  {
boilerplate_after: |
  std::cout << sum << std::endl;
  }
default_code: |
  std::array<int, 4> numbers{0, 0, 0, 0};
  int sum{0};

  for(int element : numbers)
  {
    sum += element;
  }
```

Now this loop is safe. We don't specify how many iterations, so we can't get it
wrong.

As you can see, the syntax is slightly different. Instead of separating
different parts with semicolons `;`, we use a colon `:` (which means "in"), but
also, we no longer have to access inside the array `numbers` using an index: the
range-based for loop gives us the elements of the array directly.

The range-based for-loop also allows for an additional initialisation statement,
just like `if` does.

Suppose we want to multiply each number by their index when
computing a weighted sum:

```playground: array range for loop with initialisation
id: array-range-for-loop-init
height: 220
boilerplate_before: |
  #include <array>
  #include <iostream>
  int main()
  {
boilerplate_after: |
  std::cout << weightedSum << std::endl;
  }
default_code: |
  std::array<int, 4> numbers{4, 5, 1, 8};
  int weightedSum{0};

  for(int index{0}; int element : numbers)
  {
    weightedSum += index * element;
    ++index;
  }
```

The [scope](07-statements.html#variable-scope) of `index` is limited to the `for`
loop, making clear for the reader that they don't have to worry about it after
the end of the loop.

If you wonder why this doesn't exist for the `while` loop, it's mainly because a
`while` loop with an initialisation would be very similar to a traditional `for`
loop without an iteration expression.


### break and continue

#### break

We already mentioned the keyword `break` when presenting the `switch` statement,
but it can be used with all iteration statements.

In a loop, it "breaks" out of the loop.

Suppose we have an array of numbers, and we want to find the first number that is
negative in that array.

```playground: break loop
id: break-loop
height: 280
boilerplate_before: |
  #include <array>
  #include <iostream>
  int main()
  {
boilerplate_after: |
  std::cout << firstNegative << std::endl;
  }
default_code: |
  std::array<int, 6> numbers{12, 45, -7, 8, -19, 3};
  int firstNegative {0};

  for (int number : numbers)
  {
    if (number < 0)
    {
      firstNegative = number;
      break;
    }
  }
```

Try removing the `break` to see how it would change the result.

#### continue

`continue` is used with iteration statements (it can **not** be used in a
`switch` statement). Instead of breaking out of the loop, it jumps to the next
iteration of the loop. For a `while` or do-while loop it means jumping to the
condition check. For a `for` loop it means jumping to the iteration expression,
which then proceeds to the condition check.

Suppose we get some records from a few weather stations. The data is reported in
a few arrays:
- One indicating whether the station is online or offline (boolean).
- One reporting the elevation of the station in meters.
- One reporting the raw rain precipitation in millimeters.
- And finally a calibration offset for the rain measurement (in millimeters
  too).

We want to compute the accumulated net rain precipitation of only
coastal/lowland stations. Of course, we want to skip offline stations too.

```playground: continue loop
id: continue-loop
height: 500
boilerplate_before: |
  #include <array>
  #include <iostream>
  int main()
  {
boilerplate_after: |
  std::cout << coastalRainfall << std::endl;
  }
default_code: |
  std::array<bool, 6> isOnline {true,  false, true,  true,  true,  true};
  std::array<int, 6> elevation {50,    20,    15,    850,   10,    95};
  std::array<int, 6> rawRain   {14,    30,    25,    40,    1,     18};
  std::array<int, 6> offset    {2,     0,     1,     3,     5,     2};

  int coastalRainfall {0};

  for (int i {0}; i < 6; ++i)
  {
    if (!isOnline[i])
      continue;
    
    if (elevation[i] > 200)
      continue;
    
    int netRain {rawRain[i] - offset[i]};
    if (netRain <= 0)
      continue;
    
    coastalRainfall += netRain;
  }
```

We could avoid using `continue` and only use conditional (`if`), but it would be
much harder to read:

```playground: conditional loop
id: continue-loop
height: 380
boilerplate_before: |
  #include <array>
  #include <iostream>
  int main()
  {
boilerplate_after: |
  std::cout << coastalRainfall << std::endl;
  }
default_code: |
  std::array<bool, 6> isOnline {true,  false, true,  true,  true,  true};
  std::array<int, 6> elevation {50,    20,    15,    850,   10,    95};
  std::array<int, 6> rawRain   {14,    30,    25,    40,    1,     18};
  std::array<int, 6> offset    {2,     0,     1,     3,     5,     2};

  int coastalRainfall {0};

  for (int i {0}; i < 6; ++i)
  {
    if(isOnline[i] &&
      (elevation[i] <= 200) &&
      (rawRain[i] - offset[i] > 0))
    {
      coastalRainfall += rawRain[i] - offset[i];
    }
  }
```

I think that the intent behind the code is clearer in the first version, using
the `continue` than in the second one: the code says clearly "in such and such
case, we skip to the next element". Also, the net rain is computed only once in
the first, and twice in the second.

It remains a matter of taste, but one has to consider how this scales when the
code becomes much more complicated than these simple examples.

##
There are still more statements, but we will add them later as needed. We have
enough vocabulary for now to do what we want to.

````recap
- The code is made of statements.
- **Declaration statements** introduce new "identifiers" (typically variables).
- An [expression](06-expressions.html) followed by a semicolon `;` is an
  **expression statement**.
  - If the expression is omitted, it is a **null statement**.
- Several statements can be grouped as one **compound statement** by wrapping
  them between curly braces `{` `}`.
- **Selection statements** (`if`, `switch`) allow skipping conditionally one or
  several statements.
  - These forks in the flow of execution of the program are called
    **branching** and play an important role in the software performance
    management and the hardware design.
- **Iteration statements** (`while`, do-while, `for`, range-based `for`) create
  loops where a piece of code is repeated as long as a condition verified.
  - If that condition never evaluates to `false`, the program ends-up trapped in
    the loop (infinite loop) and never ends.
  - `break` and `continue` give us more options to customise the flow of
    execution.

````

