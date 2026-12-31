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
loop, from which the program would never escape.

````pitfall> Some infinite loops are Undefined Behaviour
Before C++26, infinite loops with no side-effects (i.e. what happens in the loop
doesn't leave any visible outcome) were all "Undefined Behaviour". Since C++26,
only the "non-trivial" intinite loops with no side-effects are Undefined
Behaviour.

Undefined Behaviour (UB) is not just that the program hangs forever, trapped in
the infinite loop. It means that **anything** can happen. It could crash
instantly, or, as John F. Woods has it, it could ["make demons fly out of your
nose"](http://catb.org/jargon/html/N/nasal-demons.html).

````

Whether it is Undefined Behaviour or "only" hanging forver, it is usually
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

Since `i` gets incremented by `i * 2`, if `i` is `0`, it is never incremented,
and remains `0` forever. It creates an infinite loop.

````pitfall: Null statement
In the previous chapter, we mentioned that the null statement can be hurtful,
and a common mistake is to add a semicolon at the end of the
condition-expression of a while.

```cpp
int i{1};

while(i < 42);
{
  i += i * 2;
}
```

This would be interpreted as a `while` with a null statement as its body
statement, followed by a separate compound statement. As a result, the loop
would:
- Check whether `i` is lower than `42`, which would be true
- Since the condition is verified it would run the body statement
  - The body statement is only `;`, so nothing happens.
- The loop iteration is complete, we loop back to testing the condition `i <
  42`, which is still true.
- The next iteration is the same, and the loop never ends. The compound
  statement below is never reached.

This type of mistake can be hard to find as the compiler might not issue a
warning (at the time of writing, clang does, but GCC and msvc don't).
````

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

One of the most popular kinds of loops is the `for` loop. There are two kinds of
`for` loops: the traditional for loop, and the range-based for loop.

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

We will see later in this chapter why this sometimes matters.

````aside: Null statement
We mentioned previously that the null statement can sometimes be useful.

Suppose we have a character string (a bit of text) that contains two
pieces of information, separated by a comma. For instance: "[first name],[last
name]", and we want to only get the second part, so we want to find the index of
the comma in the string.

We could do this:
```cpp
std::string text{"Albert,Einstein"};
std::size_t index{0};

for(;(index < text.size()) && (text[index] != ','); ++index)
  ;
```

- `std::string` is a type provided by the standard library for simple strings.
- The `index` is initialised to `0`.
- Then we use a for loop to iterate over the characters of the string.
  - The for loop doesn't use the initialisation statement, which is left empty.
    This is why there is a semicolon `;` right after the opening parenthesis. It
    is a null statement.
    - The reason for having `index` declared before the `for` loop is the scope.
      If it was defined in the initialisation statement of the `for` loop, it
      would go out of scope (would become inaccessible, and in this case, also
      cease to exist) as soon as the loop ends, so we could not retrieve it.
  - The condition expression tests two things:
    - First, `(index < text.size())` tests that the index doesn't go past the
      end of the string.
    - Second, `(text[index] != ',')` checks whether the character at the current
      index is a comma.
    - The two conditions are combined using a logical "and" `&&`: if one of them
      is false, the result of the combination is `false` and the loop stops.
  - Finally, the iteration expression increments the index so that we consider
    the next character in the next iteration of the loop.
- At the end of the loop, `index` is either the index of the first character `,`
  in the text, or the same as `text.size()` if there was no comma in the text.

In this case, the null statement is used twice, deliberately. A first time
because we don't want to use the initialisation statement of the `for` loop, and
a second as the body statement of the loop, as it is enough to just increment
the `index`.
````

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

```playground: array range-based for loop 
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

The range-based for-loop also allows for an additional initialisation statement
since C++20, just like `if` does.

Suppose we want to multiply each number by their index when
computing a weighted sum:

```playground: array range-based for loop with initialisation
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

`continue` is used with iteration statements only (contrary to `break` which
could also be used to jump out of a `switch` statements). Instead of breaking
out of the loop, it jumps to the next iteration of the loop. For a `while` or
do-while loop it means jumping to the condition check. For a `for` loop it means
jumping to the iteration expression, which then proceeds to the condition check.

Suppose we get some records from a few weather stations. The data is reported in
a few arrays:
- One indicating whether the station is online or offline (boolean).
- One reporting the elevation of the station in meters.
- One reporting the raw rain precipitation in millimeters.
- And finally a calibration offset for the rain measurement (in millimeters
  too). Only the raw rain past this offset is taken into account.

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
harder to read:

```playground: conditional loop
id: no-continue-loop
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
    if(int netRain {rawRain[i] - offset[i]};
      isOnline[i] &&
      (elevation[i] <= 200) &&
      (netRain > 0))
    {
      coastalRainfall += netRain;
    }
  }
```

I think that the intent behind the code is clearer in the first version, using
the `continue` than in the second one: the code says clearly "in such and such
case, we skip to the next element". 

It remains a matter of taste, but one has to consider how this scales when the
code becomes much more complicated than these simple examples.

````aside: The benefit of the traditional for loop and its iteration expression
We promised earlier to look at why the separation of every part of the loop in
the traditional `for` loop is sometimes beneficial.

`continue` statements are a good example.

Consider the example above, written with the `continue` statements. Writing it
as a `while` loop instead would be cumbersome:

```playground: continue while loop
id: continue-while-loop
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
  int i{0};

  while (i < 6)
  {
    if (!isOnline[i])
    {
      ++i;
      continue;
    }
    
    if (elevation[i] > 200)
    {
      ++i;
      continue;
    }
    
    int netRain {rawRain[i] - offset[i]};
    if (netRain <= 0)
    {
      ++i;
      continue;
    }
    
    coastalRainfall += netRain;
    ++i;
  }
```

We had to repeat `++i` in every path that hits a `continue`. Not only is this
somewhat troublesome to write, but it is also very error-prone. Any omission
would likely cause an infinite loop. The `for` loop, having the iteration
expression specified separately avoids this problem: all execution paths will
evaluate it for every iteration.

````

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
  loops where a piece of code is repeated as long as a condition is verified.
  - If that condition never evaluates to `false`, the program ends up trapped in
    the loop (infinite loop) and never ends.
  - Loops are also branching the flow of execution.
  - `break` and `continue` give us more options to customise the flow of
    execution.
- Selection and iteration statements usually introduce their own scopes, even
  without curly brackets `{` `}`.
````

