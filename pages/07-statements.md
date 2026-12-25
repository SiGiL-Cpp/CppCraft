---
title: "07 — Statements"
prev: "06-expressions"
next: "08-functions"
---

# 07 - Statements

If [expressions](06-expressions.html) are the "verbs" in our code (they specify
what happens to the data in the program), **statements** are the sentences: a
self-standing structure expressing a complete instruction for the program.

## Declaration statements

We have already seen declaration statements without naming them when we
introduced the [variables](03-types.html#variables), and
[aggregates](04-aggregates.html).

```cpp
int i;
float f {7.5f};
std::array<char, 256UZ> string {"Hello there."};
```

Note that the initialisation part of a declaration can hold an expression (but
not a statement):

```cpp
int width {256};
int height {512};
size_t size {width * height};
```

It is possible to declare several variables in one statement.

```cpp
int i, j, k;
int width {256}, height {512};
```
We show this notation here because it is not uncommon, but we will limit its
usage to simple cases as in this example, because more elaborate usage can
become confusing. We'll get back to these sharp edges in a couple of chapters.

Variables have a **scope**, but we'll get to that in a minute.

## Expression statements

An [expression](06-expressions.html) followed by a semicolon `;` is an
expression statement. It is both one of the simplest and most used type of
statements.

```cpp
int i{0}, j{25};
i += 42 * j - 3;
```
The code above shows a declaration statement followed by an expression
statement.

### Null statements

Surprisingly enough, the expression in an expression statement is optional. Which
means this is a valid statement:

```cpp
;
```
It's called the null statement, and we'll see both how it can be useful or
hurtful shortly.

## Compound statements

A compound statement is one statement that groups any number of statements. It
wraps the statements it groups between curly braces `{` `}`.

```cpp
{
  int i;
  i = 5;
  i += 3;
  i %= 4;
}
```

This is a single compound statement (wrapping one declaration statement and 3
expression statements as one group).

### Variable scope

We mentioned in passing earlier that variables have a scope. The scope of a
variable defines where it can be accessed from: where its name is known.

A compound statement, also sometimes called a *block* introduces a new variable
scope. What that means is that variables introduced inside the compound
statement will "go out of scope" at the end of the compound statement. They may
or may not still exist, but either way, we can no longer call their name.

```playground: Variable Scope
id: variable-scope
height: 230
boilerplate_before: |
  #include <iostream>
  int main()
  {
boilerplate_after: |
  }
default_code: |
  int a {1};

  {
    int b {2};
    int c {3};
    a = b + c;
  }

  c = 2;
```
The code above fails with an error. The error says that `c` was not declared in
this scope, and points at the last line `c = 2`.

This is because as `c` was declared inside a compound statement, its scope ended
with the closing of that compound statement `}`. After this, the name `c` no
longer refers to it.

Note that `a`, which was declared in the scope above, was reachable inside the
compound statement. Its scope spans the whole exercise block, so it is
accessible. You can change the last line to `a = 2;` and see that would work.

````pitfall: Name hiding
If we were to declare in the same scope two variables with the same name, we
would face an error:

```playground: Variable Redeclaration
id: variable-redec
height: 100
boilerplate_before: |
  #include <iostream>
  int main()
  {
boilerplate_after: |
  }
default_code: |
  int a {1};

  int a {8};
```

But since the compound statement opens a new scope, we can declare inside of it
variables that have the same name as variables in the enclosing scope (as it is
no longer the same scope):

```playground: Variable Name Hiding
id: variable-name-hiding
height: 180
boilerplate_before: |
  #include <iostream>
  int main()
  {
boilerplate_after: |
  std::cout << a << "\n";
  }
default_code: |
  int a {1};

  {
    int a {8};
    a = 12;
  }
```

This is usually considered a **bad practice**, as it makes things quite
confusing.

Here, when the second variable `a` is introduced inside the compound statement,
it hides the first one. As long as this second variable `a` is in scope, the
name `a` will refer to it, making the first variable `a` inaccessible through
this name. After the compound statement ends, closing the scope at the `}`, `a`
reverts to referring to the first variable `a` declared at the first line, with
value `1`.

````

## Selection statements

### if statements

An `if` statement has two main parts:
- an expression condition,
- a conditional body statement that is executed only if the condition evaluates
  to `true`.

The condition must be placed between parentheses `(` `)` that follow the `if`.
The condition is "contextually" converted to a boolean value.

The body statement that is executed only if the condition is `true` may
or may not be a compound statement. Either way, it introduces its own scope
(like a compound statement).

```cpp
if(a > 100)
  a -= 50;
```

Instead of an expression, the condition can also be a variable declaration with
an initializer (without a semicolon `;`).

```cpp
if(int step{max - min})
{
  progress = (current - min) * 100 / step;
}
```
In the code above, we imagine that we have max and min values already declared
with a value already provided. We want to compute `progress`, but if step (`max
- min`) happened to be 0, it would lead to dividing by `0` which is Undefined
  Behaviour and would crash the program. To avoid this, we test first whether
  it is `0` or not, and only if it is not `0`, we (now safely) perform the
  computation.

Since C++17, the parentheses after the `if` keyword can also hold a separate
initialisation statement before the condition expression. The point of this
initialisation statement is that it shares the same scope as the whole `if`
statement. It is habitually used to introduce new variables needed in the `if`
statement, but not outside of it. The initialisation statement can only be an
expression statement, a simple declaration statement (ending with a semicolon
`;`), or an alias declaration (we'll see these later).

```cpp
if(int calc{(a + b) / (c % d)}; calc > 10)
{
  result = calc * 3;
}
```
In this example, the initialisation statement allows computing `calc` only once
and reusing its value in the conditional body statement, while keeping its
scope limited to the `if` statement.

### else clause

`if` statements can also have an `else` clause. The `else` clause has a
conditional body statement similar to the `if`'s. This statement is executed
only if the `if`'s condition expression evaluates to `false`.

```cpp
if(currentSpeed > 0)
  timeToDestination = distance / currentSpeed;
else
  timeToDestination = distance / minSpeed;
```

If several `if`/`else` are nested into each other, the `else` clause applies to
the `if` without an `else` that is closest to it. One common pattern of such
nesting happens when a variable is tested against several conditions:

```cpp
if(a > 100)
  result = 'A';
else if(a > 50)
  result = 'B';
else if(a > 25)
  result = 'C';
else
  result = 'D';
```

In many cases it will be clearer to instead wrap any multi-line body statement
(from an `if`, an `else` or other) inside compound statements:

```cpp
if(a > 2)
{
  if(b < 5)
    result = 4;
  else
    result = 10;
}
else
{
  if(b < 12)
    result = 8;
  else
    result = 3;
}
```

### Branching

Selection statements act like railway switches. The execution "branches", as it
will follow a single path, and reject the others.

For a long time, this has been the bane of performances.

If we picture the operations the processor must process as a ribbon, the
processor doesn't operate one instruction at a time. It is a "pipeline", with
several operations being processed simultaneously inside the processor. To put
it another way, when one instruction enters the processor's pipeline, it starts
being executed, but we don't wait for that operation to complete to start on the
next instruction: as the first operation progresses inside the execution
pipeline, the next operations enter the pipeline and start their execution as
well.

<svg width="100%">
  <line x1="-20" y1="80" x2="760" y2="80" stroke="var(--text)"/>
  <circle cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="800ms" from="-20" to="40"></animate>
  </circle>
  <circle cx="40" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="800ms" from="40" to="100"></animate>
  </circle>
  <circle cx="100" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="800ms" from="100" to="160"></animate>
  </circle>
  <circle cx="160" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="800ms" from="160" to="220"></animate>
  </circle>
  <circle cx="220" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="800ms" from="220" to="280"></animate>
  </circle>
  <circle cx="280" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="800ms" from="280" to="340"></animate>
  </circle>
  <circle cx="340" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="800ms" from="340" to="400"></animate>
    <animate attributeName="fill" repeatCount="indefinite" dur="800ms" values="var(--illus); color-mix(in lab, var(--illus) 83%, var(--illus-label) 17%)"></animate>
  </circle>
  <circle cx="400" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="color-mix(in lab, var(--illus) 83%, var(--illus-label) 17%)">
    <animate attributeName="cx" repeatCount="indefinite" dur="800ms" from="400" to="460"></animate>
    <animate attributeName="fill" repeatCount="indefinite" dur="800ms" values="color-mix(in lab, var(--illus) 83%, var(--illus-label) 17%); color-mix(in lab, var(--illus) 67%, var(--illus-label) 33%)"></animate>
  </circle>
  <circle cx="460" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="color-mix(in lab, var(--illus) 67%, var(--illus-label) 33%)">
    <animate attributeName="cx" repeatCount="indefinite" dur="800ms" from="460" to="520"></animate>
    <animate attributeName="fill" repeatCount="indefinite" dur="800ms" values="color-mix(in lab, var(--illus) 67%, var(--illus-label) 33%); color-mix(in lab, var(--illus) 50%, var(--illus-label) 50%)"></animate>
  </circle>
  <circle cx="520" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="color-mix(in lab, var(--illus) 50%, var(--illus-label) 50%)">
    <animate attributeName="cx" repeatCount="indefinite" dur="800ms" from="520" to="580"></animate>
    <animate attributeName="fill" repeatCount="indefinite" dur="800ms" values="color-mix(in lab, var(--illus) 50%, var(--illus-label) 50%); color-mix(in lab, var(--illus) 33%, var(--illus-label) 67%)"></animate>
  </circle>
  <circle cx="580" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="color-mix(in lab, var(--illus) 33%, var(--illus-label) 67%)">
    <animate attributeName="cx" repeatCount="indefinite" dur="800ms" from="580" to="640"></animate>
    <animate attributeName="fill" repeatCount="indefinite" dur="800ms" values="color-mix(in lab, var(--illus) 33%, var(--illus-label) 67%); color-mix(in lab, var(--illus) 17%, var(--illus-label) 83%)"></animate>
  </circle>
  <circle cx="640" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="color-mix(in lab, var(--illus) 17%, var(--illus-label) 83%)">
    <animate attributeName="cx" repeatCount="indefinite" dur="800ms" from="640" to="700"></animate>
    <animate attributeName="fill" repeatCount="indefinite" dur="800ms" values="color-mix(in lab, var(--illus) 17%, var(--illus-label) 83%); var(--illus-label)"></animate>
  </circle>
  <circle cx="700" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus-label)">
    <animate attributeName="cx" repeatCount="indefinite" dur="800ms" from="700" to="760"></animate>
  </circle>
  <text x="520" y="35" fill="var(--text)" text-anchor="middle" font-size="large" font-weight="bold">CPU</text>
  <rect x="370" y="5" width="300" height="140" stroke="var(--muted)" stroke-width="5" fill="none"/>
</svg>

Without conditionals, without branching, this is way more efficient. The ribbon
of instruction doesn't pause when an instruction enters the pipeline until it
finishes to push the next, one step at a time. Instead, it crams instructions
continuously inside the pipeline.

But when a branch reaches the processor, this breaks down: we need to evaluate
the condition to know which branch to follow, what instruction to execute next.

In the past, what happened was that the whole ribbon would pause, wait for that
condition to traverse the whole pipeline, and then restart pushing instructions
from the correct branch in the now empty processor's pipeline.

<svg width="100%">
  <line x1="-20" y1="80" x2="760" y2="80" stroke="var(--text)">
    <animate attributeName="x1" repeatCount="indefinite" dur="14.4s" begin="0ms"
      values="-20; 370; 370; -20; -20" keyTimes="0; 0.3611; 0.6389; 0.6389; 1"/> 
  </line>
  <line x1="-20" y1="40" x2="-20" y2="40" stroke="var(--text)">
    <animate attributeName="x2" repeatCount="indefinite" dur="14.4s" begin="800ms"
      values="-20; 310; 310; -20; -20" keyTimes="0; 0.3056; 0.5833; 0.5833; 1"/> 
    <animate attributeName="y1" repeatCount="indefinite" dur="28.8s" begin="800ms"
      values="40; 40; 80; 40; 40; -20; -20"
      keyTimes="0; 0.2731; 0.2917; 0.2917; 0.7731; 0.7917; 1"/>
    <animate attributeName="y2" repeatCount="indefinite" dur="28.8s" begin="800ms"
      values="40; 40; 80; 40; 40; -20; -20"
      keyTimes="0; 0.2731; 0.2917; 0.2917; 0.7731; 0.7917; 1"/>
    <animate attributeName="stroke-opacity" repeatCount="indefinite" dur="28.8s" begin="800ms"
      values="1; 1; 0; 1; 1" keyTimes="0; 0.7731; 0.785; 0.7917; 1"/>
  </line>
  <line x1="-20" y1="40" x2="-20" y2="80" stroke="var(--text)">
    <animate attributeName="x1" repeatCount="indefinite" dur="28.8s" begin="800ms"
      values="-20; 310; 310; -20; -20; 310; 310; -20; -20"
      keyTimes="0; 0.1528; 0.2917; 0.2917; 0.5; 0.6528; 0.7731; 0.7731; 1"/>
    <animate attributeName="x2" repeatCount="indefinite" dur="28.8s"
      values="-20; 370; 370; -20; -20; 370; 370; -20; -20"
      keyTimes="0; 0.1806; 0.3194; 0.3194; 0.5; 0.6806; 0.8009; 0.8009; 1"/> 
    <animate attributeName="y1" repeatCount="indefinite" dur="28.8s" begin="800ms"
      values="40; 40; 80; 40; 40; -20; 40; 40"
      keyTimes="0; 0.2731; 0.2917; 0.2917; 0.7731; 0.7917; 0.7917; 1"/>
  </line>
  <line x1="-20" y1="120" x2="-20" y2="120" stroke="var(--text)">
    <animate attributeName="x2" repeatCount="indefinite" dur="14.4s" begin="-13600ms"
      values="-20; 310; 310; -20; -20" keyTimes="0; 0.3056; 0.5833; 0.5833; 1"/> 
    <animate attributeName="y1" repeatCount="indefinite" dur="28.8s" begin="-13600ms"
      values="120; 120; 80; 120; 120; 180; 180"
      keyTimes="0; 0.2731; 0.2917; 0.2917; 0.7731; 0.7917; 1"/>
    <animate attributeName="y2" repeatCount="indefinite" dur="28.8s" begin="-13600ms"
      values="120; 120; 80; 120; 120; 180; 180"
      keyTimes="0; 0.2731; 0.2917; 0.2917; 0.7731; 0.7917; 1"/>
    <animate attributeName="stroke-opacity" repeatCount="indefinite" dur="28.8s" begin="-13600ms"
      values="1; 1; 0; 1; 1" keyTimes="0; 0.7731; 0.785; 0.7917; 1"/>
  </line>
  <line x1="-20" y1="120" x2="-20" y2="80" stroke="var(--text)">
    <animate attributeName="x1" repeatCount="indefinite" dur="28.8s" begin="-13600ms"
      values="-20; 310; 310; -20; -20; 310; 310; -20; -20"
      keyTimes="0; 0.1528; 0.2917; 0.2917; 0.5; 0.6528; 0.7731; 0.7731; 1"/>
    <animate attributeName="x2" repeatCount="indefinite" dur="28.8s" begin="-14400ms"
      values="-20; 370; 370; -20; -20; 370; 370; -20; -20"
      keyTimes="0; 0.1806; 0.3194; 0.3194; 0.5; 0.6806; 0.8009; 0.8009; 1"/> 
    <animate attributeName="y1" repeatCount="indefinite" dur="28.8s" begin="-13600ms"
      values="120; 120; 80; 120; 120; 180; 120; 120"
      keyTimes="0; 0.2731; 0.2917; 0.2917; 0.7731; 0.7917; 0.7917; 1"/>
  </line>
  <defs>
    <rect id="cond" x="-14" y="-14" width="28" height="28" transform="rotate(45)" />
  </defs>
  <use href="#cond" x="-20" y="80" stroke-width="1.5" stroke="var(--aside-label)" fill="var(--aside)">
    <animate attributename="x" repeatcount="indefinite" dur="28.8s" 
      values="-20; 760; 760; -20; 760; 760" 
      keyTimes="0; 0.3611; 0.5; 0.5; 0.8611; 1"/> 
    <animate attributename="fill" repeatcount="indefinite" dur="28.8s" 
      values="
        color-mix(in lab, var(--aside) 100%, var(--aside-label)); 
        color-mix(in lab, var(--aside) 100%, var(--aside-label)); 
        color-mix(in lab, var(--aside) 83%, var(--aside-label)); 
        color-mix(in lab, var(--aside) 67%, var(--aside-label)); 
        color-mix(in lab, var(--aside) 50%, var(--aside-label)); 
        color-mix(in lab, var(--aside) 33%, var(--aside-label)); 
        color-mix(in lab, var(--aside) 17%, var(--aside-label)); 
        color-mix(in lab, var(--aside) 0%, var(--aside-label)); 
        color-mix(in lab, var(--aside) 0%, var(--aside-label)); 
        color-mix(in lab, var(--aside) 100%, var(--aside-label)); 
        color-mix(in lab, var(--aside) 100%, var(--aside-label)); 
        color-mix(in lab, var(--aside) 83%, var(--aside-label)); 
        color-mix(in lab, var(--aside) 67%, var(--aside-label)); 
        color-mix(in lab, var(--aside) 50%, var(--aside-label)); 
        color-mix(in lab, var(--aside) 33%, var(--aside-label)); 
        color-mix(in lab, var(--aside) 17%, var(--aside-label)); 
        color-mix(in lab, var(--aside) 0%, var(--aside-label)); 
        color-mix(in lab, var(--aside) 0%, var(--aside-label))" 
      keyTimes="
        0; 0.1806; 0.2049; 0.2257; 0.25; 0.2743; 0.2951; 0.3194; 0.5; 
        0.5; 0.6806; 0.7049; 0.7257; 0.75; 0.7743; 0.7951; 0.8194; 1"/> 
  </use>
  <circle id="C1" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributename="cx" repeatcount="indefinite" dur="28.8s" 
      values="700; 760; -20; 310; 310; 760; -20; 310; 310; 700" 
      keyTimes="0; 0.0278; 0.0278; 0.1806; 0.3194; 0.5278; 0.5278; 0.6806; 0.8194; 1"/> 
    <animate attributename="cy" repeatcount="indefinite" dur="28.8s" 
      values="-20; -20; 40; 40; 80; 80; 40; 40; -20; -20" 
      keyTimes="0; 0.0278; 0.0278; 0.3009; 0.3194; 0.5278; 0.5278; 0.8009; 0.8194; 1"/> 
    <animate attributename="fill" repeatcount="indefinite" dur="28.8s" 
      values="
	color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.3472; 0.3704; 0.3935; 0.4167; 0.4398; 0.463; 0.4861; 0.5278; 0.5278; 1"/> 
  </circle>
  <circle id="C2" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributename="cx" repeatcount="indefinite" dur="28.8s" 
      values="700; 760; -20; 310; 310; 760; -20; 310; 310; 700" 
      keyTimes="0; 0.0278; 0.0278; 0.1806; 0.3194; 0.5278; 0.5278; 0.6806; 0.8194; 1"/> 
    <animate attributename="cy" repeatcount="indefinite" dur="28.8s" 
      values="80; 80; 120; 120; 180; 180; 120; 120; 80; 80" 
      keyTimes="0; 0.0278; 0.0278; 0.3009; 0.3194; 0.5278; 0.5278; 0.8009; 0.8194; 1"/> 
    <animate attributename="fill" repeatcount="indefinite" dur="28.8s" 
      values="
	color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 0%, var(--illus-label))" 
      keyTimes="0; 0.0278; 0.0278; 0.8472; 0.8704; 0.8935; 0.9167; 0.9398; 0.963; 0.9861; 1"/> 
  </circle>
  <circle id="C3" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributename="cx" repeatcount="indefinite" dur="28.8s" 
      values="640; 760; -20; 250; 250; 760; -20; 250; 250; 640" 
      keyTimes="0; 0.0556; 0.0556; 0.1806; 0.3194; 0.5556; 0.5556; 0.6806; 0.8194; 1"/> 
    <animate attributename="cy" repeatcount="indefinite" dur="28.8s" 
      values="-20; -20; 40; 40; 80; 80; 40; 40; -20; -20" 
      keyTimes="0; 0.0556; 0.0556; 0.3009; 0.3194; 0.5556; 0.5556; 0.8009; 0.8194; 1"/> 
    <animate attributename="fill" repeatcount="indefinite" dur="28.8s" 
      values="
	color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
	color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.375; 0.3981; 0.4213; 0.4444; 0.4676; 0.4907; 0.5139; 0.5556; 0.5556; 1"/> 
  </circle>
  <circle id="C4" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributename="cx" repeatcount="indefinite" dur="28.8s" 
      values="640; 760; -20; 250; 250; 760; -20; 250; 250; 640" 
      keyTimes="0; 0.0556; 0.0556; 0.1806; 0.3194; 0.5556; 0.5556; 0.6806; 0.8194; 1"/> 
    <animate attributename="cy" repeatcount="indefinite" dur="28.8s" 
      values="80; 80; 120; 120; 180; 180; 120; 120; 80; 80" 
      keyTimes="0; 0.0556; 0.0556; 0.3009; 0.3194; 0.5556; 0.5556; 0.8009; 0.8194; 1"/> 
    <animate attributename="fill" repeatcount="indefinite" dur="28.8s" 
      values="
        color-mix(in lab, var(--illus) 6.7999999999999%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 6.7999999999999%, var(--illus-label))" 
      keyTimes="0; 0.0139; 0.0556; 0.0556; 0.875; 0.8981; 0.9213; 0.9444; 0.9676; 0.9907; 1"/> 
  </circle>
  <circle id="C5" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributename="cx" repeatcount="indefinite" dur="28.8s" 
      values="580; 760; -20; 190; 190; 760; -20; 190; 190; 580" 
      keyTimes="0; 0.0833; 0.0833; 0.1806; 0.3194; 0.5833; 0.5833; 0.6806; 0.8194; 1"/> 
    <animate attributename="cy" repeatcount="indefinite" dur="28.8s" 
      values="-20; -20; 40; 40; 80; 80; 40; 40; -20; -20" 
      keyTimes="0; 0.0833; 0.0833; 0.3009; 0.3194; 0.5833; 0.5833; 0.8009; 0.8194; 1"/> 
    <animate attributename="fill" repeatcount="indefinite" dur="28.8s" 
      values="
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.4028; 0.4259; 0.4491; 0.4722; 0.4954; 0.5185; 0.5417; 0.5833; 0.5833; 1"/> 
  </circle>
  <circle id="C6" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributename="cx" repeatcount="indefinite" dur="28.8s" 
      values="580; 760; -20; 190; 190; 760; -20; 190; 190; 580" 
      keyTimes="0; 0.0833; 0.0833; 0.1806; 0.3194; 0.5833; 0.5833; 0.6806; 0.8194; 1"/> 
    <animate attributename="cy" repeatcount="indefinite" dur="28.8s" 
      values="80; 80; 120; 120; 180; 180; 120; 120; 80; 80" 
      keyTimes="0; 0.0833; 0.0833; 0.3009; 0.3194; 0.5833; 0.5833; 0.8009; 0.8194; 1"/> 
    <animate attributename="fill" repeatcount="indefinite" dur="28.8s" 
      values="
        color-mix(in lab, var(--illus) 29.6%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 29.6%, var(--illus-label))" 
      keyTimes="0; 0.0186; 0.0417; 0.0833; 0.0833; 0.9028; 0.9259; 0.9491; 0.9722; 0.9954; 1"/> 
  </circle>
  <circle id="C7" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributename="cx" repeatcount="indefinite" dur="28.8s" 
      values="520; 760; -20; 130; 130; 760; -20; 130; 130; 520" 
      keyTimes="0; 0.1111; 0.1111; 0.1806; 0.3194; 0.6111; 0.6111; 0.6806; 0.8194; 1"/> 
    <animate attributename="cy" repeatcount="indefinite" dur="28.8s" 
      values="-20; -20; 40; 40; 80; 80; 40; 40; -20; -20" 
      keyTimes="0; 0.1111; 0.1111; 0.3009; 0.3194; 0.6111; 0.6111; 0.8009; 0.8194; 1"/> 
    <animate attributename="fill" repeatcount="indefinite" dur="28.8s" 
      values="
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.4306; 0.4537; 0.4769; 0.5; 0.5231; 0.5463; 0.5694; 0.6111; 0.6111; 1"/> 
  </circle>
  <circle id="C8" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributename="cx" repeatcount="indefinite" dur="28.8s" 
      values="520; 760; -20; 130; 130; 760; -20; 130; 130; 520" 
      keyTimes="0; 0.1111; 0.1111; 0.1806; 0.3194; 0.6111; 0.6111; 0.6806; 0.8194; 1"/> 
    <animate attributename="cy" repeatcount="indefinite" dur="28.8s" 
      values="80; 80; 120; 120; 180; 180; 120; 120; 80; 80" 
      keyTimes="0; 0.1111; 0.1111; 0.3009; 0.3194; 0.6111; 0.6111; 0.8009; 0.8194; 1"/> 
    <animate attributename="fill" repeatcount="indefinite" dur="28.8s" 
      values="
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label))" 
      keyTimes="0; 0.0231; 0.0463; 0.0694; 0.1111; 0.1111; 0.9306; 0.9537; 0.9769; 1"/> 
  </circle>
  <circle id="C9" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributename="cx" repeatcount="indefinite" dur="28.8s" 
      values="460; 760; -20; 70; 70; 760; -20; 70; 70; 460" 
      keyTimes="0; 0.1389; 0.1389; 0.1806; 0.3194; 0.6389; 0.6389; 0.6806; 0.8194; 1"/> 
    <animate attributename="cy" repeatcount="indefinite" dur="28.8s" 
      values="-20; -20; 40; 40; 80; 80; 40; 40; -20; -20" 
      keyTimes="0; 0.1389; 0.1389; 0.3009; 0.3194; 0.6389; 0.6389; 0.8009; 0.8194; 1"/> 
    <animate attributename="fill" repeatcount="indefinite" dur="28.8s" 
      values="
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.4583; 0.4815; 0.5046; 0.5278; 0.5509; 0.5741; 0.5972; 0.6389; 0.6389; 1"/> 
  </circle>
  <circle id="C10" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributename="cx" repeatcount="indefinite" dur="28.8s" 
      values="460; 760; -20; 70; 70; 760; -20; 70; 70; 460" 
      keyTimes="0; 0.1389; 0.1389; 0.1806; 0.3194; 0.6389; 0.6389; 0.6806; 0.8194; 1"/> 
    <animate attributename="cy" repeatcount="indefinite" dur="28.8s" 
      values="80; 80; 120; 120; 180; 180; 120; 120; 80; 80" 
      keyTimes="0; 0.1389; 0.1389; 0.3009; 0.3194; 0.6389; 0.6389; 0.8009; 0.8194; 1"/> 
    <animate attributename="fill" repeatcount="indefinite" dur="28.8s" 
      values="
        color-mix(in lab, var(--illus) 70.2000000000001%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 70.2000000000001%, var(--illus-label))" 
      keyTimes="0; 0.0046; 0.0278; 0.0509; 0.0741; 0.0972; 0.1389; 0.1389; 0.9583; 0.9815; 1"/> 
  </circle>
  <circle id="C11" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributename="cx" repeatcount="indefinite" dur="28.8s" 
      values="400; 760; -20; 10; 10; 760; -20; 10; 10; 400" 
      keyTimes="0; 0.1667; 0.1667; 0.1806; 0.3194; 0.6667; 0.6667; 0.6806; 0.8194; 1"/> 
    <animate attributename="cy" repeatcount="indefinite" dur="28.8s" 
      values="-20; -20; 40; 40; 80; 80; 40; 40; -20; -20" 
      keyTimes="0; 0.1667; 0.1667; 0.3009; 0.3194; 0.6667; 0.6667; 0.8009; 0.8194; 1"/> 
    <animate attributename="fill" repeatcount="indefinite" dur="28.8s" 
      values="
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.4861; 0.5093; 0.5324; 0.5556; 0.5787; 0.6019; 0.625; 0.6667; 0.6667; 1"/> 
  </circle>
  <circle id="C12" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributename="cx" repeatcount="indefinite" dur="28.8s" 
      values="400; 760; -20; 10; 10; 760; -20; 10; 10; 400" 
      keyTimes="0; 0.1667; 0.1667; 0.1806; 0.3194; 0.6667; 0.6667; 0.6806; 0.8194; 1"/> 
    <animate attributename="cy" repeatcount="indefinite" dur="28.8s" 
      values="80; 80; 120; 120; 180; 180; 120; 120; 80; 80" 
      keyTimes="0; 0.1667; 0.1667; 0.3009; 0.3194; 0.6667; 0.6667; 0.8009; 0.8194; 1"/> 
    <animate attributename="fill" repeatcount="indefinite" dur="28.8s" 
      values="
        color-mix(in lab, var(--illus) 89.8%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 89.8%, var(--illus-label))" 
      keyTimes="0; 0.0093; 0.0324; 0.0556; 0.0787; 0.1019; 0.125; 0.1667; 0.1667; 0.9861; 1"/> 
  </circle>
  <circle id="C13" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributename="cx" repeatcount="indefinite" dur="28.8s" 
      values="340; 760; -20; -20; 760; -20; -20; 340" 
      keyTimes="0; 0.1944; 0.1944; 0.3333; 0.6944; 0.6944; 0.8333; 1"/> 
    <animate attributename="fill" repeatcount="indefinite" dur="28.8s" 
      values="
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.0139; 0.037; 0.0602; 0.0833; 0.1065; 0.1296; 0.1528; 0.1944; 0.1944; 0.5139; 0.537; 0.5602; 0.5833; 0.6065; 0.6296; 0.6528; 0.6944; 0.6944; 1"/> 
  </circle>
  <circle id="C14" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributename="cx" repeatcount="indefinite" dur="28.8s" 
      values="280; 760; -20; -20; 760; -20; -20; 280" 
      keyTimes="0; 0.2222; 0.2222; 0.3611; 0.7222; 0.7222; 0.8611; 1"/> 
    <animate attributename="fill" repeatcount="indefinite" dur="28.8s" 
      values="
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.0417; 0.0648; 0.088; 0.1111; 0.1343; 0.1574; 0.1806; 0.2222; 0.2222; 0.5417; 0.5648; 0.588; 0.6111; 0.6343; 0.6574; 0.6806; 0.7222; 0.7222; 1"/> 
  </circle>
  <circle id="C15" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributename="cx" repeatcount="indefinite" dur="28.8s" 
      values="220; 760; -20; -20; 760; -20; -20; 220" 
      keyTimes="0; 0.25; 0.25; 0.3889; 0.75; 0.75; 0.8889; 1"/> 
    <animate attributename="fill" repeatcount="indefinite" dur="28.8s" 
      values="
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.0694; 0.0926; 0.1157; 0.1389; 0.162; 0.1852; 0.2083; 0.25; 0.25; 0.5694; 0.5926; 0.6157; 0.6389; 0.662; 0.6852; 0.7083; 0.75; 0.75; 1"/> 
  </circle>
  <circle id="C16" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributename="cx" repeatcount="indefinite" dur="28.8s" 
      values="160; 760; -20; -20; 760; -20; -20; 160" 
      keyTimes="0; 0.2778; 0.2778; 0.4167; 0.7778; 0.7778; 0.9167; 1"/> 
    <animate attributename="fill" repeatcount="indefinite" dur="28.8s" 
      values="
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.0972; 0.1204; 0.1435; 0.1667; 0.1898; 0.213; 0.2361; 0.2778; 0.2778; 0.5972; 0.6204; 0.6435; 0.6667; 0.6898; 0.713; 0.7361; 0.7778; 0.7778; 1"/> 
  </circle>
  <circle id="C17" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributename="cx" repeatcount="indefinite" dur="28.8s" 
      values="100; 760; -20; -20; 760; -20; -20; 100" 
      keyTimes="0; 0.3056; 0.3056; 0.4444; 0.8056; 0.8056; 0.9444; 1"/> 
    <animate attributename="fill" repeatcount="indefinite" dur="28.8s" 
      values="
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.125; 0.1481; 0.1713; 0.1944; 0.2176; 0.2407; 0.2639; 0.3056; 0.3056; 0.625; 0.6481; 0.6713; 0.6944; 0.7176; 0.7407; 0.7639; 0.8056; 0.8056; 1"/> 
  </circle>
  <circle id="C18" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributename="cx" repeatcount="indefinite" dur="28.8s" 
      values="40; 760; -20; -20; 760; -20; -20; 40" 
      keyTimes="0; 0.3333; 0.3333; 0.4722; 0.8333; 0.8333; 0.9722; 1"/> 
    <animate attributename="fill" repeatcount="indefinite" dur="28.8s" 
      values="
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
        color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.1528; 0.1759; 0.1991; 0.2222; 0.2454; 0.2685; 0.2917; 0.3333; 0.3333; 0.6528; 0.6759; 0.6991; 0.7222; 0.7454; 0.7685; 0.7917; 0.8333; 0.8333; 1"/> 
  </circle>
  <text x="520" y="35" fill="var(--text)" text-anchor="middle" font-size="large" font-weight="bold">CPU</text>
  <rect x="370" y="5" width="300" height="140" stroke="var(--muted)" stroke-width="5" fill="none"/>
</svg>

If we suppose a processor that would have had 5 instructions simultaneously in
its pipeline, the conditional would then cost about 5 times more than other
instructions, since 0 other instructions are processed while it traverses the
pipeline, instead of 4.

Nowadays, this has changed. Modern processors have something called "branch
prediction". There are different quality of branch prediction, but the general
principle is as follows: instead of stalling, emptying the pipeline while the
condition goes through, and restarting, it takes one branch (trying to predict
the right one), and continues to cram it in the processor's pipeline along the
condition evaluation.
- If it guessed right, that's perfect: no time has been wasted, the execution
  simply continues.
- If it was wrong, these processors have a specific mechanism that allows to
  "roll back" these instructions from the wrong branch that had their execution
  started. It's super-fast, and yields an empty pipeline as if nothing had
  happened. Then we start refilling that pipeline with the correct instructions
  from the selected branch.

This is much faster than the previous method, especially as processors are
really good at predicting correctly. Many conditions are skewed one way or
another. For instance, we usually expect errors to be exceptional occurrences.
We will still check for errors often, but with the expectation that is should
generally pass the check. As another example, configuration values are usually
very stable, changing only very rarely. The branch predictor can memorise that
branches on such values always favour a specific outcome, and predict
accordingly (until the user changes the setting, at which point the prediction
will be wrong a few times before revising its prediction).

Every time we guess correctly, the cost of branching is 0.

<svg width="100%">
<line x1="-20" y1="80" x2="760" y2="80" stroke="var(--text)">
    <animate attributeName="x1" repeatCount="indefinite" dur="20.8s" 
      values="-20; 370; 370; -20; -20; 370; 370; -20; -20" 
      keyTimes="0; 0.25; 0.4423; 0.4423; 0.5; 0.75; 0.9423; 0.9423; 1"/> 
</line>
<line x1="-20" y1="40" x2="-20" y2="40" stroke="var(--text)">
    <animate attributeName="x2" repeatCount="indefinite" dur="20.8s" 
      values="-20; -20; 310; 310; -20; -20; 310; 310; -20; -20" 
      keyTimes="0; 0.0385; 0.25; 0.4423; 0.4423; 0.5385; 0.75; 0.9423; 0.9423; 1"/> 
    <animate attributeName="y1" repeatCount="indefinite" dur="20.8s" 
      values="-20; -20; 40; 40; 80; 40; 40; -20; -20" 
      keyTimes="0; 0.0385; 0.0385; 0.4167; 0.4423; 0.4423; 0.9167; 0.9423; 1"/> 
    <animate attributeName="y2" repeatCount="indefinite" dur="20.8s" 
      values="-20; -20; 40; 40; 80; 40; 40; -20; -20" 
      keyTimes="0; 0.0385; 0.0385; 0.4167; 0.4423; 0.4423; 0.9167; 0.9423; 1"/> 
    <animate attributeName="stroke-opacity" repeatCount="indefinite" dur="20.8s" 
      values="1; 1; 0; 1; 1" 
      keyTimes="0; 0.8846; 0.9359; 0.9423; 1"/> 
</line>
<line x1="-20" y1="40" x2="-20" y2="80" stroke="var(--text)">
    <animate attributeName="x1" repeatCount="indefinite" dur="20.8s" 
      values="-20; -20; 310; 310; -20; -20; 310; 310; -20; -20" 
      keyTimes="0; 0.0385; 0.25; 0.4423; 0.4423; 0.5385; 0.75; 0.9167; 0.9167; 1"/> 
    <animate attributeName="x2" repeatCount="indefinite" dur="20.8s" 
      values="-20; 370; 370; -20; -20; 370; 370; -20; -20" 
      keyTimes="0; 0.25; 0.4423; 0.4423; 0.5; 0.75; 0.9167; 0.9167; 1"/> 
    <animate attributeName="y1" repeatCount="indefinite" dur="20.8s" 
      values="40; 40; 80; 40; 40; -20; 40; 40" 
      keyTimes="0; 0.4167; 0.4423; 0.4423; 0.9167; 0.9423; 0.9423; 1"/> 
</line>
<line x1="-20" y1="120" x2="-20" y2="120" stroke="var(--text)">
    <animate attributeName="x2" repeatCount="indefinite" dur="20.8s" 
      values="-20; -20; 310; 310; -20; -20; 310; 310; -20; -20" 
      keyTimes="0; 0.0385; 0.25; 0.4423; 0.4423; 0.5385; 0.75; 0.9423; 0.9423; 1"/> 
    <animate attributeName="y1" repeatCount="indefinite" dur="20.8s" 
      values="120; 120; 180; 180; 120; 120; 80; 120; 120" 
      keyTimes="0; 0.4167; 0.4423; 0.5385; 0.5385; 0.9167; 0.9423; 0.9423; 1"/> 
    <animate attributeName="y2" repeatCount="indefinite" dur="20.8s" 
      values="120; 120; 180; 180; 120; 120; 80; 120; 120" 
      keyTimes="0; 0.4167; 0.4423; 0.5385; 0.5385; 0.9167; 0.9423; 0.9423; 1"/> 
    <animate attributeName="stroke-opacity" repeatCount="indefinite" dur="20.8s" 
      values="1; 1; 0; 1; 1" 
      keyTimes="0; 0.3846; 0.4359; 0.4423; 1"/> 
</line>
<line x1="-20" y1="120" x2="-20" y2="80" stroke="var(--text)">
    <animate attributeName="x1" repeatCount="indefinite" dur="20.8s" 
      values="-20; -20; 310; 310; -20; -20; 310; 310; -20; -20" 
      keyTimes="0; 0.0385; 0.25; 0.4167; 0.4167; 0.5385; 0.75; 0.9423; 0.9423; 1"/> 
    <animate attributeName="x2" repeatCount="indefinite" dur="20.8s" 
      values="-20; 370; 370; -20; -20; 370; 370; -20; -20" 
      keyTimes="0; 0.25; 0.4167; 0.4167; 0.5; 0.75; 0.9423; 0.9423; 1"/> 
    <animate attributeName="y1" repeatCount="indefinite" dur="20.8s" 
      values="120; 120; 180; 120; 120; 80; 120; 120" 
      keyTimes="0; 0.4167; 0.4423; 0.4423; 0.9167; 0.9423; 0.9423; 1"/> 
</line>
<defs>
<rect id="cond" x="-14" y="-14" width="28" height="28" transform="rotate(45)"></rect>
</defs>
<use href="#cond" x="-20" y="80" stroke-width="1.5" stroke="var(--aside-label)" fill="var(--aside)">
    <animate attributeName="x" repeatCount="indefinite" dur="20.8s" 
      values="-20; 760; -20; 760" 
      keyTimes="0; 0.5; 0.5; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--aside) 100%, var(--aside-label)); 
color-mix(in lab, var(--aside) 100%, var(--aside-label)); 
color-mix(in lab, var(--aside) 83%, var(--aside-label)); 
color-mix(in lab, var(--aside) 67%, var(--aside-label)); 
color-mix(in lab, var(--aside) 50%, var(--aside-label)); 
color-mix(in lab, var(--aside) 33%, var(--aside-label)); 
color-mix(in lab, var(--aside) 17%, var(--aside-label)); 
color-mix(in lab, var(--aside) 0%, var(--aside-label)); 
color-mix(in lab, var(--aside) 0%, var(--aside-label)); 
color-mix(in lab, var(--aside) 100%, var(--aside-label)); 
color-mix(in lab, var(--aside) 100%, var(--aside-label)); 
color-mix(in lab, var(--aside) 83%, var(--aside-label)); 
color-mix(in lab, var(--aside) 67%, var(--aside-label)); 
color-mix(in lab, var(--aside) 50%, var(--aside-label)); 
color-mix(in lab, var(--aside) 33%, var(--aside-label)); 
color-mix(in lab, var(--aside) 17%, var(--aside-label)); 
color-mix(in lab, var(--aside) 0%, var(--aside-label)); 
color-mix(in lab, var(--aside) 0%, var(--aside-label))" 
      keyTimes="0; 0.25; 0.2821; 0.3141; 0.3462; 0.3782; 0.4103; 0.4423; 0.5; 0.5; 0.75; 0.7821; 0.8141; 0.8462; 0.8782; 0.9103; 0.9423; 1"/> 
</use>
<circle id="C1" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="760; 760; -20; 760; 760" 
      keyTimes="0; 0.0385; 0.0385; 0.5385; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 40; 40; 80; 80" 
      keyTimes="0; 0.0385; 0.0385; 0.25; 0.2885; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label))" 
      keyTimes="0; 0.0385; 0.0385; 0.2885; 0.3205; 0.3526; 0.3846; 0.4167; 0.4487; 0.4808; 1"/> 
</circle>
<circle id="C2" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="760; 760; -20; 310; 310; 760; 760" 
      keyTimes="0; 0.0385; 0.0385; 0.25; 0.4423; 0.7308; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="180; 180; 120; 120; 180; 180" 
      keyTimes="0; 0.0385; 0.0385; 0.4167; 0.4423; 1"/> 
</circle>
<circle id="C3" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="760; 760; -20; 760; 760" 
      keyTimes="0; 0.0769; 0.0769; 0.5769; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 40; 40; 80; 80" 
      keyTimes="0; 0.0769; 0.0769; 0.2885; 0.3269; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label))" 
      keyTimes="0; 0.0769; 0.0769; 0.3269; 0.359; 0.391; 0.4231; 0.4551; 0.4872; 0.5192; 1"/> 
</circle>
<circle id="C4" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="760; 760; -20; 250; 250; 760; 760" 
      keyTimes="0; 0.0769; 0.0769; 0.25; 0.4423; 0.7692; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="180; 180; 120; 120; 180; 180" 
      keyTimes="0; 0.0769; 0.0769; 0.4167; 0.4423; 1"/> 
</circle>
<circle id="C5" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="760; 760; -20; 760; 760" 
      keyTimes="0; 0.1154; 0.1154; 0.6154; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 40; 40; 80; 80" 
      keyTimes="0; 0.1154; 0.1154; 0.3269; 0.3654; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label))" 
      keyTimes="0; 0.1154; 0.1154; 0.3654; 0.3974; 0.4295; 0.4615; 0.4936; 0.5256; 0.5577; 1"/> 
</circle>
<circle id="C6" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="760; 760; -20; 190; 190; 760; 760" 
      keyTimes="0; 0.1154; 0.1154; 0.25; 0.4423; 0.8077; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="180; 180; 120; 120; 180; 180" 
      keyTimes="0; 0.1154; 0.1154; 0.4167; 0.4423; 1"/> 
</circle>
<circle id="C7" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="760; 760; -20; 760; 760" 
      keyTimes="0; 0.1538; 0.1538; 0.6538; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 40; 40; 80; 80" 
      keyTimes="0; 0.1538; 0.1538; 0.3654; 0.4038; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label))" 
      keyTimes="0; 0.1538; 0.1538; 0.4038; 0.4359; 0.4679; 0.5; 0.5321; 0.5641; 0.5962; 1"/> 
</circle>
<circle id="C8" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="760; 760; -20; 130; 130; 760; 760" 
      keyTimes="0; 0.1538; 0.1538; 0.25; 0.4423; 0.8462; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="180; 180; 120; 120; 180; 180" 
      keyTimes="0; 0.1538; 0.1538; 0.4167; 0.4423; 1"/> 
</circle>
<circle id="C9" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="760; 760; -20; 760; 760" 
      keyTimes="0; 0.1923; 0.1923; 0.6923; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 40; 40; 80; 80" 
      keyTimes="0; 0.1923; 0.1923; 0.4038; 0.4423; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label))" 
      keyTimes="0; 0.1923; 0.1923; 0.4423; 0.4744; 0.5064; 0.5385; 0.5705; 0.6026; 0.6346; 1"/> 
</circle>
<circle id="C10" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="760; 760; -20; 70; 70; 760; 760" 
      keyTimes="0; 0.1923; 0.1923; 0.25; 0.4423; 0.8846; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="180; 180; 120; 120; 180; 180" 
      keyTimes="0; 0.1923; 0.1923; 0.4167; 0.4423; 1"/> 
</circle>
<circle id="C11" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="760; 760; -20; 760; 760" 
      keyTimes="0; 0.2308; 0.2308; 0.7308; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 40; 40; 80; 80" 
      keyTimes="0; 0.2308; 0.2308; 0.4167; 0.4423; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label))" 
      keyTimes="0; 0.2308; 0.2308; 0.4808; 0.5128; 0.5449; 0.5769; 0.609; 0.641; 0.6731; 1"/> 
</circle>
<circle id="C12" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="760; 760; -20; 10; 10; 760; 760" 
      keyTimes="0; 0.2308; 0.2308; 0.25; 0.4423; 0.9231; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="180; 180; 120; 120; 180; 180" 
      keyTimes="0; 0.2308; 0.2308; 0.4167; 0.4423; 1"/> 
</circle>
<circle id="C13" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="760; 760; -20; 760; 760" 
      keyTimes="0; 0.2692; 0.2692; 0.7692; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 40; 40; 80; 80" 
      keyTimes="0; 0.2692; 0.2692; 0.4167; 0.4423; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label))" 
      keyTimes="0; 0.2692; 0.2692; 0.5192; 0.5513; 0.5833; 0.6154; 0.6474; 0.6795; 0.7115; 1"/> 
</circle>
<circle id="C14" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="760; 760; -20; 760; 760" 
      keyTimes="0; 0.3077; 0.3077; 0.8077; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 40; 40; 80; 80" 
      keyTimes="0; 0.3077; 0.3077; 0.4167; 0.4423; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label))" 
      keyTimes="0; 0.3077; 0.3077; 0.5577; 0.5897; 0.6218; 0.6538; 0.6859; 0.7179; 0.75; 1"/> 
</circle>
<circle id="C15" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="760; 760; -20; 760; 760" 
      keyTimes="0; 0.3462; 0.3462; 0.8462; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 40; 40; 80; 80" 
      keyTimes="0; 0.3462; 0.3462; 0.4167; 0.4423; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label))" 
      keyTimes="0; 0.3462; 0.3462; 0.5962; 0.6282; 0.6603; 0.6923; 0.7244; 0.7564; 0.7885; 1"/> 
</circle>
<circle id="C16" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="760; 760; -20; 760; 760" 
      keyTimes="0; 0.3846; 0.3846; 0.8846; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 40; 40; 80; 80" 
      keyTimes="0; 0.3846; 0.3846; 0.4167; 0.4423; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label))" 
      keyTimes="0; 0.3846; 0.3846; 0.6346; 0.6667; 0.6987; 0.7308; 0.7628; 0.7949; 0.8269; 1"/> 
</circle>
<circle id="C17" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="760; 760; -20; 760; 760" 
      keyTimes="0; 0.4231; 0.4231; 0.9231; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 50; 80; 80" 
      keyTimes="0; 0.4231; 0.4231; 0.4423; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label))" 
      keyTimes="0; 0.4231; 0.4231; 0.6731; 0.7051; 0.7372; 0.7692; 0.8013; 0.8333; 0.8654; 1"/> 
</circle>
<circle id="C18" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="760; 760; -20; 760; 760" 
      keyTimes="0; 0.4615; 0.4615; 0.9615; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label))" 
      keyTimes="0; 0.4615; 0.4615; 0.7115; 0.7436; 0.7756; 0.8077; 0.8397; 0.8718; 0.9038; 1"/> 
</circle>
<circle id="C19" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="700; 760; 760; -20; 700" 
      keyTimes="0; 0.0385; 0.5385; 0.5385; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 120; 120; 80; 80" 
      keyTimes="0; 0.5385; 0.5385; 0.75; 0.7885; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label))" 
      keyTimes="0; 0.5385; 0.5385; 0.7885; 0.8205; 0.8526; 0.8846; 0.9167; 0.9487; 0.9808; 1"/> 
</circle>
<circle id="C20" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="400; 760; 760; -20; 310; 310; 400" 
      keyTimes="0; 0.2308; 0.5385; 0.5385; 0.75; 0.9423; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="-20; -20; 40; 40; -20; -20" 
      keyTimes="0; 0.5385; 0.5385; 0.9167; 0.9423; 1"/> 
</circle>
<circle id="C21" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="640; 760; 760; -20; 640" 
      keyTimes="0; 0.0769; 0.5769; 0.5769; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 120; 120; 80; 80" 
      keyTimes="0; 0.5769; 0.5769; 0.7885; 0.8269; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 10.2%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 10.2%, var(--illus-label))" 
      keyTimes="0; 0.0192; 0.5769; 0.5769; 0.8269; 0.859; 0.891; 0.9231; 0.9551; 0.9872; 1"/> 
</circle>
<circle id="C22" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="340; 760; 760; -20; 250; 250; 340" 
      keyTimes="0; 0.2692; 0.5769; 0.5769; 0.75; 0.9423; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="-20; -20; 40; 40; -20; -20" 
      keyTimes="0; 0.5769; 0.5769; 0.9167; 0.9423; 1"/> 
</circle>
<circle id="C23" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="580; 760; 760; -20; 580" 
      keyTimes="0; 0.1154; 0.6154; 0.6154; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 120; 120; 80; 80" 
      keyTimes="0; 0.6154; 0.6154; 0.8269; 0.8654; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 29.8%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 29.8%, var(--illus-label))" 
      keyTimes="0; 0.0256; 0.0577; 0.6154; 0.6154; 0.8654; 0.8974; 0.9295; 0.9615; 0.9936; 1"/> 
</circle>
<circle id="C24" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="280; 760; 760; -20; 190; 190; 280" 
      keyTimes="0; 0.3077; 0.6154; 0.6154; 0.75; 0.9423; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="-20; -20; 40; 40; -20; -20" 
      keyTimes="0; 0.6154; 0.6154; 0.9167; 0.9423; 1"/> 
</circle>
<circle id="C25" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="520; 760; 760; -20; 520" 
      keyTimes="0; 0.1538; 0.6538; 0.6538; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 120; 120; 80; 80" 
      keyTimes="0; 0.6538; 0.6538; 0.8654; 0.9038; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label))" 
      keyTimes="0; 0.0321; 0.0641; 0.0962; 0.6538; 0.6538; 0.9038; 0.9359; 0.9679; 1"/> 
</circle>
<circle id="C26" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="220; 760; 760; -20; 130; 130; 220" 
      keyTimes="0; 0.3462; 0.6538; 0.6538; 0.75; 0.9423; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="-20; -20; 40; 40; -20; -20" 
      keyTimes="0; 0.6538; 0.6538; 0.9167; 0.9423; 1"/> 
</circle>
<circle id="C27" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="460; 760; 760; -20; 460" 
      keyTimes="0; 0.1923; 0.6923; 0.6923; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 120; 120; 80; 80" 
      keyTimes="0; 0.6923; 0.6923; 0.9038; 0.9423; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 70.2%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 70.2%, var(--illus-label))" 
      keyTimes="0; 0.0064; 0.0385; 0.0705; 0.1026; 0.1346; 0.6923; 0.6923; 0.9423; 0.9744; 1"/> 
</circle>
<circle id="C28" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="160; 760; 760; -20; 70; 70; 160" 
      keyTimes="0; 0.3846; 0.6923; 0.6923; 0.75; 0.9423; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="-20; -20; 40; 40; -20; -20" 
      keyTimes="0; 0.6923; 0.6923; 0.9167; 0.9423; 1"/> 
</circle>
<circle id="C29" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="400; 760; 760; -20; 400" 
      keyTimes="0; 0.2308; 0.7308; 0.7308; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 120; 120; 80; 80" 
      keyTimes="0; 0.7308; 0.7308; 0.9167; 0.9423; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 89.8%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 89.8%, var(--illus-label))" 
      keyTimes="0; 0.0128; 0.0449; 0.0769; 0.109; 0.141; 0.1731; 0.7308; 0.7308; 0.9808; 1"/> 
</circle>
<circle id="C30" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="100; 760; 760; -20; 10; 10; 100" 
      keyTimes="0; 0.4231; 0.7308; 0.7308; 0.75; 0.9423; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="-20; -20; 40; 40; -20; -20" 
      keyTimes="0; 0.7308; 0.7308; 0.9167; 0.9423; 1"/> 
</circle>
<circle id="C31" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="340; 760; 760; -20; 340" 
      keyTimes="0; 0.2692; 0.7692; 0.7692; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 120; 120; 80; 80" 
      keyTimes="0; 0.7692; 0.7692; 0.9167; 0.9423; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.0192; 0.0513; 0.0833; 0.1154; 0.1474; 0.1795; 0.2115; 0.7692; 0.7692; 1"/> 
</circle>
<circle id="C32" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="280; 760; 760; -20; 280" 
      keyTimes="0; 0.3077; 0.8077; 0.8077; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 120; 120; 80; 80" 
      keyTimes="0; 0.8077; 0.8077; 0.9167; 0.9423; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.0577; 0.0897; 0.1218; 0.1538; 0.1859; 0.2179; 0.25; 0.8077; 0.8077; 1"/> 
</circle>
<circle id="C33" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="220; 760; 760; -20; 220" 
      keyTimes="0; 0.3462; 0.8462; 0.8462; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 120; 120; 80; 80" 
      keyTimes="0; 0.8462; 0.8462; 0.9167; 0.9423; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.0962; 0.1282; 0.1603; 0.1923; 0.2244; 0.2564; 0.2885; 0.8462; 0.8462; 1"/> 
</circle>
<circle id="C34" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="160; 760; 760; -20; 160" 
      keyTimes="0; 0.3846; 0.8846; 0.8846; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 120; 120; 80; 80" 
      keyTimes="0; 0.8846; 0.8846; 0.9167; 0.9423; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.1346; 0.1667; 0.1987; 0.2308; 0.2628; 0.2949; 0.3269; 0.8846; 0.8846; 1"/> 
</circle>
<circle id="C35" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="100; 760; 760; -20; 100" 
      keyTimes="0; 0.4231; 0.9231; 0.9231; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="20.8s" 
      values="80; 80; 110; 80; 80" 
      keyTimes="0; 0.9231; 0.9231; 0.9423; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.1731; 0.2051; 0.2372; 0.2692; 0.3013; 0.3333; 0.3654; 0.9231; 0.9231; 1"/> 
</circle>
<circle id="C36" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="20.8s" 
      values="40; 760; 760; -20; 40" 
      keyTimes="0; 0.4615; 0.9615; 0.9615; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="20.8s" 
      values="color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.2115; 0.2436; 0.2756; 0.3077; 0.3397; 0.3718; 0.4038; 0.9615; 0.9615; 1"/> 
</circle>
<text x="520" y="35" fill="var(--text)" text-anchor="middle" font-size="large" font-weight="bold">CPU</text>
<rect x="370" y="5" width="300" height="140" stroke="var(--muted)" stroke-width="5" fill="none"></rect>
</svg>

On the other hand, when we guess wrong, the cost is more, instead. The roll-back
is very fast, but nowadays processing pipelines are several times longer than
they used to be, and once all instructions of the wrong branch have been rolled
back the pipeline needs refilling as before.


<svg width="100%">
<line x1="-20" y1="80" x2="760" y2="80" stroke="var(--text)">
    <animate attributeName="x1" repeatCount="indefinite" dur="33.6s" 
      values="-20; 370; 370; -20; -20; 370; 370; -20; -20" 
      keyTimes="0; 0.1548; 0.3452; 0.3452; 0.5; 0.6548; 0.8452; 0.8452; 1"/> 
</line>
<line x1="-20" y1="40" x2="-20" y2="40" stroke="var(--text)">
    <animate attributeName="x2" repeatCount="indefinite" dur="33.6s" 
      values="-20; -20; 310; 310; -20; -20; 310; 310; -20; -20" 
      keyTimes="0; 0.0238; 0.1548; 0.3452; 0.3452; 0.5238; 0.6548; 0.8452; 0.8452; 1"/> 
    <animate attributeName="y1" repeatCount="indefinite" dur="33.6s" 
      values="-20; -20; 40; 40; 80; 40; 40; -20; -20" 
      keyTimes="0; 0.0238; 0.0238; 0.3294; 0.3452; 0.3452; 0.8294; 0.8452; 1"/> 
    <animate attributeName="y2" repeatCount="indefinite" dur="33.6s" 
      values="-20; -20; 40; 40; 80; 40; 40; -20; -20" 
      keyTimes="0; 0.0238; 0.0238; 0.3294; 0.3452; 0.3452; 0.8294; 0.8452; 1"/> 
    <animate attributeName="stroke-opacity" repeatCount="indefinite" dur="33.6s" 
      values="1; 1; 0; 1; 1" 
      keyTimes="0; 0.8294; 0.8413; 0.8452; 1"/> 
</line>
<line x1="-20" y1="40" x2="-20" y2="80" stroke="var(--text)">
    <animate attributeName="x1" repeatCount="indefinite" dur="33.6s" 
      values="-20; -20; 310; 310; -20; -20; 310; 310; -20; -20" 
      keyTimes="0; 0.0238; 0.1548; 0.3452; 0.3452; 0.5238; 0.6548; 0.8294; 0.8294; 1"/> 
    <animate attributeName="x2" repeatCount="indefinite" dur="33.6s" 
      values="-20; 370; 370; -20; -20; 370; 370; -20; -20" 
      keyTimes="0; 0.1548; 0.3452; 0.3452; 0.5; 0.6548; 0.8294; 0.8294; 1"/> 
    <animate attributeName="y1" repeatCount="indefinite" dur="33.6s" 
      values="40; 40; 80; 40; 40; -20; 40; 40" 
      keyTimes="0; 0.3294; 0.3452; 0.3452; 0.8294; 0.8452; 0.8452; 1"/> 
</line>
<line x1="-20" y1="120" x2="-20" y2="120" stroke="var(--text)">
    <animate attributeName="x2" repeatCount="indefinite" dur="33.6s" 
      values="-20; -20; 310; 310; -20; -20; 310; 310; -20; -20" 
      keyTimes="0; 0.0238; 0.1548; 0.3452; 0.3452; 0.5238; 0.6548; 0.8452; 0.8452; 1"/> 
    <animate attributeName="y1" repeatCount="indefinite" dur="33.6s" 
      values="120; 120; 180; 180; 120; 120; 80; 120; 120" 
      keyTimes="0; 0.3294; 0.3452; 0.5238; 0.5238; 0.8294; 0.8452; 0.8452; 1"/> 
    <animate attributeName="y2" repeatCount="indefinite" dur="33.6s" 
      values="120; 120; 180; 180; 120; 120; 80; 120; 120" 
      keyTimes="0; 0.3294; 0.3452; 0.5238; 0.5238; 0.8294; 0.8452; 0.8452; 1"/> 
    <animate attributeName="stroke-opacity" repeatCount="indefinite" dur="33.6s" 
      values="1; 1; 0; 1; 1" 
      keyTimes="0; 0.3294; 0.3413; 0.3452; 1"/> 
</line>
<line x1="-20" y1="120" x2="-20" y2="80" stroke="var(--text)">
    <animate attributeName="x1" repeatCount="indefinite" dur="33.6s" 
      values="-20; -20; 310; 310; -20; -20; 310; 310; -20; -20" 
      keyTimes="0; 0.0238; 0.1548; 0.3294; 0.3294; 0.5238; 0.6548; 0.8452; 0.8452; 1"/> 
    <animate attributeName="x2" repeatCount="indefinite" dur="33.6s" 
      values="-20; 370; 370; -20; -20; 370; 370; -20; -20" 
      keyTimes="0; 0.1548; 0.3294; 0.3294; 0.5; 0.6548; 0.8452; 0.8452; 1"/> 
    <animate attributeName="y1" repeatCount="indefinite" dur="33.6s" 
      values="120; 120; 180; 120; 120; 80; 120; 120" 
      keyTimes="0; 0.3294; 0.3452; 0.3452; 0.8294; 0.8452; 0.8452; 1"/> 
</line>
<defs>
<rect id="cond" x="-14" y="-14" width="28" height="28" transform="rotate(45)"></rect>
</defs>
<use href="#cond" x="-20" y="80" stroke-width="1.5" stroke="var(--aside-label)" fill="var(--aside)">
    <animate attributeName="x" repeatCount="indefinite" dur="33.6s" 
      values="-20; 760; 760; -20; 760; 760" 
      keyTimes="0; 0.3095; 0.5; 0.5; 0.8095; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="33.6s" 
      values="color-mix(in lab, var(--aside) 100%, var(--aside-label)); 
color-mix(in lab, var(--aside) 100%, var(--aside-label)); 
color-mix(in lab, var(--aside) 83%, var(--aside-label)); 
color-mix(in lab, var(--aside) 67%, var(--aside-label)); 
color-mix(in lab, var(--aside) 50%, var(--aside-label)); 
color-mix(in lab, var(--aside) 33%, var(--aside-label)); 
color-mix(in lab, var(--aside) 17%, var(--aside-label)); 
color-mix(in lab, var(--aside) 0%, var(--aside-label)); 
color-mix(in lab, var(--aside) 0%, var(--aside-label)); 
color-mix(in lab, var(--aside) 100%, var(--aside-label)); 
color-mix(in lab, var(--aside) 100%, var(--aside-label)); 
color-mix(in lab, var(--aside) 83%, var(--aside-label)); 
color-mix(in lab, var(--aside) 67%, var(--aside-label)); 
color-mix(in lab, var(--aside) 50%, var(--aside-label)); 
color-mix(in lab, var(--aside) 33%, var(--aside-label)); 
color-mix(in lab, var(--aside) 17%, var(--aside-label)); 
color-mix(in lab, var(--aside) 0%, var(--aside-label)); 
color-mix(in lab, var(--aside) 0%, var(--aside-label))" 
      keyTimes="0; 0.1548; 0.1756; 0.1935; 0.2143; 0.2351; 0.253; 0.2738; 0.5; 0.5; 0.6548; 0.6756; 0.6935; 0.7143; 0.7351; 0.753; 0.7738; 1"/> 
</use>
<circle id="C1" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="580; 580; -20; 310; 310; 760; -20; 610; 580; 580" 
      keyTimes="0; 0.0238; 0.0238; 0.1548; 0.3452; 0.5238; 0.5238; 0.7738; 0.7817; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="33.6s" 
      values="80; 80; 40; 40; 80; 80; 40; 40; 80; 80" 
      keyTimes="0; 0.0238; 0.0238; 0.3294; 0.3452; 0.5238; 0.5238; 0.6548; 0.6786; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="33.6s" 
      values="color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 20.2%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.369; 0.3889; 0.4087; 0.4286; 0.4484; 0.4683; 0.4881; 0.5238; 0.5238; 0.6786; 0.6984; 0.7183; 0.7381; 0.7579; 0.7738; 0.7817; 1"/> 
    <animate attributeName="opacity" repeatCount="indefinite" dur="33.6s" 
      values="0; 0; 1; 1; 0; 0" 
      keyTimes="0; 0.0238; 0.0238; 0.7738; 0.7817; 1"/> 
</circle>
<circle id="C2" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="700; 760; -20; 610; 580; 580; -20; 310; 310; 700" 
      keyTimes="0; 0.0238; 0.0238; 0.2738; 0.2817; 0.5238; 0.5238; 0.6548; 0.8452; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="33.6s" 
      values="80; 80; 120; 120; 80; 80; 120; 120; 80; 80" 
      keyTimes="0; 0.0238; 0.0238; 0.1548; 0.1786; 0.5238; 0.5238; 0.8294; 0.8452; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="33.6s" 
      values="color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 20.2%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label))" 
      keyTimes="0; 0.0238; 0.0238; 0.1786; 0.1984; 0.2183; 0.2381; 0.2579; 0.2738; 0.2817; 0.869; 0.8889; 0.9087; 0.9286; 0.9484; 0.9683; 0.9881; 1"/> 
    <animate attributeName="opacity" repeatCount="indefinite" dur="33.6s" 
      values="1; 1; 0; 0; 1; 1" 
      keyTimes="0; 0.2738; 0.2817; 0.5238; 0.5238; 1"/> 
</circle>
<circle id="C3" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="520; 520; -20; 250; 250; 760; -20; 550; 550; 520; 520" 
      keyTimes="0; 0.0476; 0.0476; 0.1548; 0.3452; 0.5476; 0.5476; 0.7738; 0.7817; 0.7897; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="33.6s" 
      values="80; 80; 40; 40; 80; 80; 40; 40; 80; 80" 
      keyTimes="0; 0.0476; 0.0476; 0.3294; 0.3452; 0.5476; 0.5476; 0.6786; 0.7024; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="33.6s" 
      values="color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 39.8%, var(--illus-label)); 
color-mix(in lab, var(--illus) 39.8%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.3929; 0.4127; 0.4325; 0.4524; 0.4722; 0.4921; 0.5119; 0.5476; 0.5476; 0.7024; 0.7222; 0.7421; 0.7619; 0.7738; 0.7817; 0.7897; 1"/> 
    <animate attributeName="opacity" repeatCount="indefinite" dur="33.6s" 
      values="0; 0; 1; 1; 0; 0" 
      keyTimes="0; 0.0476; 0.0476; 0.7817; 0.7897; 1"/> 
</circle>
<circle id="C4" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="640; 760; -20; 550; 550; 520; 520; -20; 250; 250; 640" 
      keyTimes="0; 0.0476; 0.0476; 0.2738; 0.2817; 0.2897; 0.5476; 0.5476; 0.6548; 0.8452; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="33.6s" 
      values="80; 80; 120; 120; 80; 80; 120; 120; 80; 80" 
      keyTimes="0; 0.0476; 0.0476; 0.1786; 0.2024; 0.5476; 0.5476; 0.8294; 0.8452; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="33.6s" 
      values="color-mix(in lab, var(--illus) 10.2%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 39.8%, var(--illus-label)); 
color-mix(in lab, var(--illus) 39.8%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 10.2%, var(--illus-label))" 
      keyTimes="0; 0.0119; 0.0476; 0.0476; 0.2024; 0.2222; 0.2421; 0.2619; 0.2738; 0.2817; 0.2897; 0.8929; 0.9127; 0.9325; 0.9524; 0.9722; 0.9921; 1"/> 
    <animate attributeName="opacity" repeatCount="indefinite" dur="33.6s" 
      values="1; 1; 0; 0; 1; 1" 
      keyTimes="0; 0.2817; 0.2897; 0.5476; 0.5476; 1"/> 
</circle>
<circle id="C5" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="460; 460; -20; 190; 190; 760; -20; 490; 490; 460; 460" 
      keyTimes="0; 0.0714; 0.0714; 0.1548; 0.3452; 0.5714; 0.5714; 0.7738; 0.7897; 0.7976; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="33.6s" 
      values="80; 80; 40; 40; 80; 80; 40; 40; 80; 80" 
      keyTimes="0; 0.0714; 0.0714; 0.3294; 0.3452; 0.5714; 0.5714; 0.7024; 0.7262; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="33.6s" 
      values="color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 60.2%, var(--illus-label)); 
color-mix(in lab, var(--illus) 60.2%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.4167; 0.4365; 0.4563; 0.4762; 0.496; 0.5159; 0.5357; 0.5714; 0.5714; 0.7262; 0.746; 0.7659; 0.7738; 0.7897; 0.7976; 1"/> 
    <animate attributeName="opacity" repeatCount="indefinite" dur="33.6s" 
      values="0; 0; 1; 1; 0; 0" 
      keyTimes="0; 0.0714; 0.0714; 0.7897; 0.7976; 1"/> 
</circle>
<circle id="C6" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="580; 760; -20; 490; 490; 460; 460; -20; 190; 190; 580" 
      keyTimes="0; 0.0714; 0.0714; 0.2738; 0.2897; 0.2976; 0.5714; 0.5714; 0.6548; 0.8452; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="33.6s" 
      values="80; 80; 120; 120; 80; 80; 120; 120; 80; 80" 
      keyTimes="0; 0.0714; 0.0714; 0.2024; 0.2262; 0.5714; 0.5714; 0.8294; 0.8452; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="33.6s" 
      values="color-mix(in lab, var(--illus) 29.8%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 60.2%, var(--illus-label)); 
color-mix(in lab, var(--illus) 60.2%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 29.8%, var(--illus-label))" 
      keyTimes="0; 0.0159; 0.0357; 0.0714; 0.0714; 0.2262; 0.246; 0.2659; 0.2738; 0.2897; 0.2976; 0.9167; 0.9365; 0.9563; 0.9762; 0.996; 1"/> 
    <animate attributeName="opacity" repeatCount="indefinite" dur="33.6s" 
      values="1; 1; 0; 0; 1; 1" 
      keyTimes="0; 0.2897; 0.2976; 0.5714; 0.5714; 1"/> 
</circle>
<circle id="C7" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="400; 400; -20; 130; 130; 760; -20; 430; 430; 400; 400" 
      keyTimes="0; 0.0952; 0.0952; 0.1548; 0.3452; 0.5952; 0.5952; 0.7738; 0.7976; 0.8056; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="33.6s" 
      values="80; 80; 40; 40; 80; 80; 40; 40; 80; 80" 
      keyTimes="0; 0.0952; 0.0952; 0.3294; 0.3452; 0.5952; 0.5952; 0.7262; 0.75; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="33.6s" 
      values="color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 79.8%, var(--illus-label)); 
color-mix(in lab, var(--illus) 79.8%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.4405; 0.4603; 0.4802; 0.5; 0.5198; 0.5397; 0.5595; 0.5952; 0.5952; 0.75; 0.7698; 0.7738; 0.7976; 0.8056; 1"/> 
    <animate attributeName="opacity" repeatCount="indefinite" dur="33.6s" 
      values="0; 0; 1; 1; 0; 0" 
      keyTimes="0; 0.0952; 0.0952; 0.7976; 0.8056; 1"/> 
</circle>
<circle id="C8" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="520; 760; -20; 430; 430; 400; 400; -20; 130; 130; 520" 
      keyTimes="0; 0.0952; 0.0952; 0.2738; 0.2976; 0.3056; 0.5952; 0.5952; 0.6548; 0.8452; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="33.6s" 
      values="80; 80; 120; 120; 80; 80; 120; 120; 80; 80" 
      keyTimes="0; 0.0952; 0.0952; 0.2262; 0.25; 0.5952; 0.5952; 0.8294; 0.8452; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="33.6s" 
      values="color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 79.8%, var(--illus-label)); 
color-mix(in lab, var(--illus) 79.8%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label))" 
      keyTimes="0; 0.0198; 0.0397; 0.0595; 0.0952; 0.0952; 0.25; 0.2698; 0.2738; 0.2976; 0.3056; 0.9405; 0.9603; 0.9802; 1"/> 
    <animate attributeName="opacity" repeatCount="indefinite" dur="33.6s" 
      values="1; 1; 0; 0; 1; 1" 
      keyTimes="0; 0.2976; 0.3056; 0.5952; 0.5952; 1"/> 
</circle>
<circle id="C9" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="340; 340; -20; 70; 70; 760; -20; 370; 370; 340; 340" 
      keyTimes="0; 0.119; 0.119; 0.1548; 0.3452; 0.619; 0.619; 0.7738; 0.8056; 0.8135; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="33.6s" 
      values="80; 80; 40; 40; 80; 80; 40; 40; 80; 80" 
      keyTimes="0; 0.119; 0.119; 0.3294; 0.3452; 0.619; 0.619; 0.75; 0.7738; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="33.6s" 
      values="color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.4643; 0.4841; 0.504; 0.5238; 0.5437; 0.5635; 0.5833; 0.619; 0.619; 0.7738; 0.8056; 0.8135; 1"/> 
    <animate attributeName="opacity" repeatCount="indefinite" dur="33.6s" 
      values="0; 0; 1; 1; 0; 0" 
      keyTimes="0; 0.119; 0.119; 0.8056; 0.8135; 1"/> 
</circle>
<circle id="C10" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="460; 760; -20; 370; 370; 340; 340; -20; 70; 70; 460" 
      keyTimes="0; 0.119; 0.119; 0.2738; 0.3056; 0.3135; 0.619; 0.619; 0.6548; 0.8452; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="33.6s" 
      values="80; 80; 120; 120; 80; 80; 120; 120; 80; 80" 
      keyTimes="0; 0.119; 0.119; 0.25; 0.2738; 0.619; 0.619; 0.8294; 0.8452; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="33.6s" 
      values="color-mix(in lab, var(--illus) 70.2%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 70.2%, var(--illus-label))" 
      keyTimes="0; 0.004; 0.0238; 0.0437; 0.0635; 0.0833; 0.119; 0.119; 0.2738; 0.3056; 0.3135; 0.9643; 0.9841; 1"/> 
    <animate attributeName="opacity" repeatCount="indefinite" dur="33.6s" 
      values="1; 1; 0; 0; 1; 1" 
      keyTimes="0; 0.3056; 0.3135; 0.619; 0.619; 1"/> 
</circle>
<circle id="C11" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="310; 310; -20; 10; 10; 760; -20; 310; 310" 
      keyTimes="0; 0.1429; 0.1429; 0.1548; 0.3452; 0.6429; 0.6429; 0.7738; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="33.6s" 
      values="-20; -20; 40; 40; 80; 80; 40; 40; -20; -20" 
      keyTimes="0; 0.1429; 0.1429; 0.3294; 0.3452; 0.6429; 0.6429; 0.8294; 0.8452; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="33.6s" 
      values="color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.4881; 0.5079; 0.5278; 0.5476; 0.5675; 0.5873; 0.6071; 0.6429; 0.6429; 1"/> 
</circle>
<circle id="C12" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="400; 760; -20; 310; 310; -20; 10; 10; 400" 
      keyTimes="0; 0.1429; 0.1429; 0.2738; 0.6429; 0.6429; 0.6548; 0.8452; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="33.6s" 
      values="80; 80; 120; 120; 180; 180; 120; 120; 80; 80" 
      keyTimes="0; 0.1429; 0.1429; 0.3294; 0.3452; 0.6429; 0.6429; 0.8294; 0.8452; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="33.6s" 
      values="color-mix(in lab, var(--illus) 89.8%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 89.8%, var(--illus-label))" 
      keyTimes="0; 0.0079; 0.0278; 0.0476; 0.0675; 0.0873; 0.1071; 0.1429; 0.1429; 0.9881; 1"/> 
</circle>
<circle id="C13" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="340; 760; -20; -20; 760; -20; -20; 340" 
      keyTimes="0; 0.1667; 0.1667; 0.3571; 0.6667; 0.6667; 0.8571; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="33.6s" 
      values="color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.0119; 0.0317; 0.0516; 0.0714; 0.0913; 0.1111; 0.131; 0.1667; 0.1667; 0.5119; 0.5317; 0.5516; 0.5714; 0.5913; 0.6111; 0.631; 0.6667; 0.6667; 1"/> 
</circle>
<circle id="C14" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="280; 760; -20; -20; 760; -20; -20; 280" 
      keyTimes="0; 0.1905; 0.1905; 0.381; 0.6905; 0.6905; 0.881; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="33.6s" 
      values="color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.0357; 0.0556; 0.0754; 0.0952; 0.1151; 0.1349; 0.1548; 0.1905; 0.1905; 0.5357; 0.5556; 0.5754; 0.5952; 0.6151; 0.6349; 0.6548; 0.6905; 0.6905; 1"/> 
</circle>
<circle id="C15" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="220; 760; -20; -20; 760; -20; -20; 220" 
      keyTimes="0; 0.2143; 0.2143; 0.4048; 0.7143; 0.7143; 0.9048; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="33.6s" 
      values="color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.0595; 0.0794; 0.0992; 0.119; 0.1389; 0.1587; 0.1786; 0.2143; 0.2143; 0.5595; 0.5794; 0.5992; 0.619; 0.6389; 0.6587; 0.6786; 0.7143; 0.7143; 1"/> 
</circle>
<circle id="C16" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="160; 760; -20; -20; 760; -20; -20; 160" 
      keyTimes="0; 0.2381; 0.2381; 0.4286; 0.7381; 0.7381; 0.9286; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="33.6s" 
      values="color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.0833; 0.1032; 0.123; 0.1429; 0.1627; 0.1825; 0.2024; 0.2381; 0.2381; 0.5833; 0.6032; 0.623; 0.6429; 0.6627; 0.6825; 0.7024; 0.7381; 0.7381; 1"/> 
</circle>
<circle id="C17" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="100; 760; -20; -20; 760; -20; -20; 100" 
      keyTimes="0; 0.2619; 0.2619; 0.4524; 0.7619; 0.7619; 0.9524; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="33.6s" 
      values="color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.1071; 0.127; 0.1468; 0.1667; 0.1865; 0.2063; 0.2262; 0.2619; 0.2619; 0.6071; 0.627; 0.6468; 0.6667; 0.6865; 0.7063; 0.7262; 0.7619; 0.7619; 1"/> 
</circle>
<circle id="C18" cx="-20" cy="80" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="40; 760; -20; -20; 760; -20; -20; 40" 
      keyTimes="0; 0.2857; 0.2857; 0.4762; 0.7857; 0.7857; 0.9762; 1"/> 
    <animate attributeName="fill" repeatCount="indefinite" dur="33.6s" 
      values="color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 83%, var(--illus-label)); 
color-mix(in lab, var(--illus) 67%, var(--illus-label)); 
color-mix(in lab, var(--illus) 50%, var(--illus-label)); 
color-mix(in lab, var(--illus) 33%, var(--illus-label)); 
color-mix(in lab, var(--illus) 17%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 0%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label)); 
color-mix(in lab, var(--illus) 100%, var(--illus-label))" 
      keyTimes="0; 0.131; 0.1508; 0.1706; 0.1905; 0.2103; 0.2302; 0.25; 0.2857; 0.2857; 0.631; 0.6508; 0.6706; 0.6905; 0.7103; 0.7302; 0.75; 0.7857; 0.7857; 1"/> 
</circle>
<circle id="C19" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="250; 250; -20; 250; 250; -20; 250; 250" 
      keyTimes="0; 0.1667; 0.1667; 0.2738; 0.6667; 0.6667; 0.7738; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="33.6s" 
      values="-20; -20; 120; 120; 180; 180; 40; 40; -20; -20" 
      keyTimes="0; 0.1667; 0.1667; 0.3294; 0.3452; 0.6667; 0.6667; 0.8294; 0.8452; 1"/> 
</circle>
<circle id="C20" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="190; 190; -20; 190; 190; -20; 190; 190" 
      keyTimes="0; 0.1905; 0.1905; 0.2738; 0.6905; 0.6905; 0.7738; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="33.6s" 
      values="-20; -20; 120; 120; 180; 180; 40; 40; -20; -20" 
      keyTimes="0; 0.1905; 0.1905; 0.3294; 0.3452; 0.6905; 0.6905; 0.8294; 0.8452; 1"/> 
</circle>
<circle id="C21" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="130; 130; -20; 130; 130; -20; 130; 130" 
      keyTimes="0; 0.2143; 0.2143; 0.2738; 0.7143; 0.7143; 0.7738; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="33.6s" 
      values="-20; -20; 120; 120; 180; 180; 40; 40; -20; -20" 
      keyTimes="0; 0.2143; 0.2143; 0.3294; 0.3452; 0.7143; 0.7143; 0.8294; 0.8452; 1"/> 
</circle>
<circle id="C22" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="70; 70; -20; 70; 70; -20; 70; 70" 
      keyTimes="0; 0.2381; 0.2381; 0.2738; 0.7381; 0.7381; 0.7738; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="33.6s" 
      values="-20; -20; 120; 120; 180; 180; 40; 40; -20; -20" 
      keyTimes="0; 0.2381; 0.2381; 0.3294; 0.3452; 0.7381; 0.7381; 0.8294; 0.8452; 1"/> 
</circle>
<circle id="C23" cx="-20" cy="40" r="18" stroke-width="1.5" stroke="var(--illus-label)" fill="var(--illus)">
    <animate attributeName="cx" repeatCount="indefinite" dur="33.6s" 
      values="10; 10; -20; 10; 10; -20; 10; 10" 
      keyTimes="0; 0.2619; 0.2619; 0.2738; 0.7619; 0.7619; 0.7738; 1"/> 
    <animate attributeName="cy" repeatCount="indefinite" dur="33.6s" 
      values="-20; -20; 120; 120; 180; 180; 40; 40; -20; -20" 
      keyTimes="0; 0.2619; 0.2619; 0.3294; 0.3452; 0.7619; 0.7619; 0.8294; 0.8452; 1"/> 
</circle>
<text x="520" y="35" fill="var(--text)" text-anchor="middle" font-size="large" font-weight="bold">CPU</text>
<rect x="370" y="5" width="300" height="140" stroke="var(--muted)" stroke-width="5" fill="none"></rect>
</svg>


So the situation with these more modern architectures is very different from
before: branching on conditions that are almost always `true` and only
occasionally `false`, or on conditions that are almost always `false` and only
occasionally `true` cost much less than before. On the other hand, conditions
that don't follow any pattern and are equally distributed (equiprobability), are
even more expensive than before (relative to other instructions).

We mentioned earlier that not all branch-predictors are equal. Low-end
processors can have branch predictors that are not as performant as high-end
processors, leading to sometimes significant differences in performance.
For instance, high-end predictors can detect complex patterns alternating
branches over multiple iterations, allowing them to guess correctly in complex
situations that lower-end predictors might see as random and fail to predict.

It will be helpful to have that in mind because it will help understanding why
the language and a lot of code gets to great length to avoid branching, but also
to understand that this landscape has changed not so long ago, in a way that
does **not** make the problem vanish, but changes its dynamic.

````aside> [[likely]]/[[unlikely]]
C++20 gives us a tool to nudge the branch prediction one way or the other: the
attributes `[[likely]]` and `[[unlikely]]`.

This is an advanced tool for very specific cases, not something to use
everywhere. The compiler is free to ignore it: it's only a hint. But also, by
getting it wrong, we can really damage the performances. Code evolves, and it is
not so unlikely that the attribute could remain when the probabilities change,
making what is correct today wrong tomorrow.

In an `if` statement, the attribute comes after the condition, before the body.
In an `else` clause, it comes right after the `else`. Confusingly, in a
`switch` statement (next section), it comes before the `case` keyword.

I would recommend only using these based on (profile-guided) profiling
measurement suggesting that the compiler gets the prediction wrong.
````

````aside: To learn more on branch prediction
As always we presented here a [functional model](index.html#functional-models)
of branch prediction in this course. There are more nuances to this topic. To
learn more about it I recommend the blog article [Branch predictor: How many
"if"s are too many?](https://blog.cloudflare.com/branch-predictor/).
````
 
### switch statements

The `switch` statement can be a good alternative to `if` / `else if` chains. It
selects and executes one statement out of several options. Unfortunately it is
also a specific tool for a specific usage with a number of sharp edges.

Like the `if` it has a condition expression (which can also be a simple
declaration), but instead of converting it to a boolean value, it compares the
value of the expression against several options provided as "labels". But here is
our first sharp edge: the value of that expression must be an integral or
enumeration type. `int`, `char`, `bool`, or an `enum` value that we will see
later, but no character string, no floating-point, no custom types.

There are two types of labels:
- `case`, followed by a constant expression. If the condition expression
  evaluates to the value of that constant expression, the execution resumes from
  that label.
- `default`. This label is the catch-all for values that don't match other
  labels. In this sense, it is similar to the `else` clause of an `if`
  statement.

````pitfall
But there is a severe trap: instead of jumping over the rejected alternative
statements, like the `if` jumping over an `else` clause, the `switch` executes
all the statements after the label it jumps to unless we tell it to skip, with
the keyword `break`.

It is easy to forget and can lead to puzzling errors.
````

```cpp
int result = 0;

switch(a)
{
  case 20:
    result = 1;
  case 40:
    result = 2;
    break;
  case 80:
    result = 4;
    [[fallthrough]];
  case 100:
    result += 8;
    break;
  default:
    result = 16;
    break;
}
```

In this example, note that the first `case`, `20`, has no `break`. This means
that when `a` is `20`, `result = 1` will be executed, and then it will continue
executing, going to `result = 2`, and then `break`. This is the confusing case
we mentioned before: because `break` was forgotten, execution continues, and
overwrites `result`. Observing this program, it will look as if `case 20` is
inexplicably ignored, yielding instead the result expected for `case 40`.

Most compilers will issue a "warning" in such case. Although warnings are usually
non-blocking (unless explicitly configured to be treated as errors), it can
save a lot of time to pay attention to them.

`case 40` has a break, and will thus safely jump outside of the `switch` after
setting `result` to `2`.

`case 80` and `case 100` illustrate a case where we might want to use this
fallthrough behaviour: because `case 100` modifies `result` instead of setting
its value, by omitting deliberately the `break` for `case 80`, this case sets
`result` to `12`: `4 + 8`. We said before that most compilers issue a "warning"
when a label falls through to the next. Here, we use the attribute
`[[fallthrough]];` to tell the compiler that this behaviour here is desired,
which removes the warning.

Any other value will go to the `default` case, setting `result` to `16`.

````aside> Why is it so finicky?
As often, there is a good reason for these constraints. The reason is that the
very point of a `switch` statement is to be more efficient than an `if`/`else
if`/`else` sequence, most of the time, ideally by minimising the amount of
[branching](#branching).

One technique to make the `switch` more efficient than a series of `if`/`else
if`/`if` uses `jump tables`. A jump table is an array containing the different
destinations to jump to (the case label location in the code).

Instead of testing each value one by one, the compiler uses the value tested
(the value of the condition expression) as an index into the jump table.

If the values are small and contiguous they are used directly, but even when
they aren't the compiler can use simple linear arithmetic (offsetting,
scaling) to transform the tested value into a convenient index.

For the example above, it could for instance subtract 20 and divide by 20. `case
20` becomes index `0`, `case 40` index `1`, `case 80` index `3`, and `case 100`
index `4`. Instead of comparing `a` with many different values, we can compute
that index (`(a - 20) / 20`), and make only one comparison:
- index 0: is `a` exactly `20`? If yes, then jump to `case 20`, otherwise, jump
  to `default`.
- index 1: is `a` exactly `40`? If yes, then jump to `case 40`, otherwise, jump
  to `default`.
- index 2: jump to `default`.
- index 3: is `a` exactly `80`? If yes, then jump to `case 80`, otherwise, jump
  to `default`.
- index 4: is `a` exactly `100`? If yes, then jump to `case 100`, otherwise,
  jump to `default`.
- any other index: jump to default.

There are other tricks for different cases, such as using dichotomy to converge
quickly towards the right test for cases where the `case` values are sparse.

Floating points are [too treacherous](./01-data.html#bytes-as-floating-point-)
to survive reliably such clever manipulations. Consider for instance that `0.1f
+ 0.2f` is **not** equal to `0.3f`. It would be very error-prone.

Strings have their own challenge. They are inherently arrays (many characters),
making value comparison more involved than for single values.

````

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
we want to do something, and then decide if we should loop: have the test on the
condition expression happen after executing the body statement. This is what the
`do-while` statement offers.

Suppose we want to isolate every digit of an integer into an array.

- We can extract the right-most digit of a number using the modulo `%` operator.
  It gives the remainder of the Euclidiean division. If we take the remainder of
  the Euclidian division by 10 (`n % 10`), it gives us the right-most digit.
- Then, if we divide (integer division) the number by `10`, we discard the
  right-most digit.
- We now have a new right-most digit to extract, so we can repeat these
  operations
- You might remember we said earlier that whenever we create a loop in the
  execution flow, we have to be careful about its stopping condition. In this
  case we will stop when there is nothing left from the initial number.

Let's look at how we could implement this with a `while`, and why we would
likely prefer using a do-while statement instead.


```playground: while isolate digits
id: while-isolate-digits
height: 250
boilerplate_before: |
  #include <array>
  #include <iostream>
  int main()
  {
boilerplate_after: |
  std::cout << "{" << digits[0];

  for(size_t i = 1; i < digits.size(); ++i)
    std::cout << ", " << digits[i];

    std::cout << "}" << std::endl;
  }
default_code: |
  int number{3132979};
  std::array<int, 15> digits{};
  int currentIndex{0};

  while(number)
  {
    digits[currentIndex] = number % 10;
    number /= 10;
    currentIndex++;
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
