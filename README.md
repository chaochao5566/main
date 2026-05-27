# C Hello World

This repository contains a minimal C program that prints `Hello, World!`.

## Create

Create a file named `hello_world.c` with the following program:

```c
#include <stdio.h>

int main(void) {
    printf("Hello, World!\n");
    return 0;
}
```

## Compile

```sh
gcc hello_world.c -o hello_world
```

## Run

```sh
./hello_world
```

Expected output:

```text
Hello, World!
```
