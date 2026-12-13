---
title: no-unreachable-loop
rule_type: problem
related_rules:
- no-unreachable
- no-constant-condition
- no-unmodified-loop-condition
- for-direction
---


A loop that can never reach the second iteration is a possible error in the code.

```js
for (let i = 0; i < arr.length; i++) {
    if (arr[i].name === myName) {
        doSomething(arr[i]);
        // break was supposed to be here
    }
    break;
}
```

If the body should run at most once, an `if` statement can make that intent clearer than a loop.

## Rule Details

This rule reports loops whose bodies always exit before reaching a second iteration. It analyzes the paths through the body, including paths that end with `break`, `return`, or `throw`.

By default, it checks `while`, `do-while`, `for`, `for-in`, and `for-of` loops.

## Options

The `ignore` option is an array of loop types to skip. It defaults to `[]`.

* `"WhileStatement"` skips `while` loops.
* `"DoWhileStatement"` skips `do-while` loops.
* `"ForStatement"` skips `for` loops.
* `"ForInStatement"` skips `for-in` loops.
* `"ForOfStatement"` skips `for-of` loops.

## Examples

### Default behavior

Examples of **incorrect** code for this rule:

::: incorrect

```js
/*eslint no-unreachable-loop: "error"*/

while (foo) {
    doSomething(foo);
    foo = foo.parent;
    break;
}

function verifyList(head) {
    let item = head;
    do {
        if (verify(item)) {
            return true;
        } else {
            return false;
        }
    } while (item);
}

function findSomething(arr) {
    for (let i = 0; i < arr.length; i++) {
        if (isSomething(arr[i])) {
            return arr[i];
        } else {
            throw new Error("Doesn't exist.");
        }
    }
}

for (key in obj) {
    if (key.startsWith("_")) {
        break;
    }
    firstKey = key;
    firstValue = obj[key];
    break;
}

for (foo of bar) {
    if (foo.id === id) {
        doSomething(foo);
    }
    break;
}
```

:::

Examples of **correct** code for this rule:

::: correct

```js
/*eslint no-unreachable-loop: "error"*/

while (foo) {
    doSomething(foo);
    foo = foo.parent;
}

function verifyList(head) {
    let item = head;
    do {
        if (verify(item)) {
            item = item.next;
        } else {
            return false;
        }
    } while (item);

    return true;
}

function findSomething(arr) {
    for (let i = 0; i < arr.length; i++) {
        if (isSomething(arr[i])) {
            return arr[i];
        }
    }
    throw new Error("Doesn't exist.");
}

for (key in obj) {
    if (key.startsWith("_")) {
        continue;
    }
    firstKey = key;
    firstValue = obj[key];
    break;
}

for (foo of bar) {
    if (foo.id === id) {
        doSomething(foo);
        break;
    }
}
```

:::

The rule analyzes the loop body. It allows these loops, whose conditions or inputs limit them to one iteration.

Examples of additional **correct** code for this rule:

::: correct

```js
/*eslint no-unreachable-loop: "error"*/

do {
    doSomething();
} while (false)

for (let i = 0; i < 1; i++) {
    doSomething(i);
}

for (const a of [1]) {
    doSomething(a);
}
```

:::

### Ignore specific loop types

Examples of **correct** code for this rule with the `"ignore"` option:

::: correct

```js
/*eslint no-unreachable-loop: ["error", { "ignore": ["ForInStatement", "ForOfStatement"] }]*/

for (let key in obj) {
  hasEnumerableProperties = true;
  break;
}

for (const a of b) break;
```

:::

## Known Limitations

Static code path analysis, in general, does not evaluate conditions. Due to this fact, this rule might miss reporting cases such as the following:

```js
for (let i = 0; i < 10; i++) {
    doSomething(i);
    if (true) {
        break;
    }
}
```
