Hello & Welcome!

The last part was mostly boring theory about what makes a container tick, but this time we actually will get to building one. We will be building this in C, but the concepts do not change much, so if you know any systems programming language, you can follow along.

The last time we were here, we defined a goal for ourselves, that our program should be able to run this command:
`keksule [cmd] [arg1] [arg2]...[argN]`

Let's go ahead and start building

## Parsing the user's input

The first step to actually running the user's command is figuring out what the command is! Let's extract the user's desired command from the command line arguments and tell them what we will be doing.

Here's the process:
- A user launches our program with this command: `keksule ls -arl /`
- We read the desired command from the arguments
- We output `running: ls -arl /`

That's it. This is what the [feature/first-exec](https://github.com/PeasPilaf/keksule/tree/feature/first-exec/podman.c) branch does

Go ahead and try to build this yourself, or look at the implementation below.

```C
#include <stdio.h> // For fprintf, printf, stderr
#include <stdlib.h> // For exit, EXIT_FAILURE

int main(int argc, char *argv[]) {
    if (argc < 2) {
        fprintf(stderr, "Usage: %s <command> [args...]\n", argv[0]);
        exit(EXIT_FAILURE);
    }

    printf("running: %s", argv[1]);
    for (int i = 2; i < argc; i++) {
        printf(" %s", argv[i]);
    }
    printf("\n");

    // Actual command execution logic would go here

    return 0;
}
```

If you have `gcc` installed, and in your path, save your file to `keksule.c` Now, we can simply compile it with gcc by doing:
`gcc keksule.c -o keksule -Wall -Werror -std=c99` and we should get a `keksule` executable. If we run our executable as described above
we should get the desired output:

`running: ls -arl /`

## Running the user's command

Great work! We can now already fetch the user's command, and tell them what we are going to do, but we don't actually run their command yet. 
Let's do it 

We will use the `execvp` function to run the user's command. When `execvp` successfully runs, it replaces the currently running program with the user's command, and then runs it.


```C
#include <stdio.h>  // For fprintf, printf, perror, stderr
#include <stdlib.h> // For exit, EXIT_FAILURE
#include <unistd.h> // For execvp

int main(int argc, char *argv[]) {
   
    if (argc < 2) {
        fprintf(stderr, "Usage: %s <command> [args...]\n", argv[0]);
        exit(EXIT_FAILURE);
    }

    printf("running: %s", argv[1]);
    for (int i = 2; i < argc; i++) {
        printf(" %s", argv[i]);
    }
    printf("\n");
    
    execvp(argv[1], argv + 1);
    perror("execvp failed");
    exit(EXIT_FAILURE);

    return 0;
}
```

If we now compile & run our program, it should actually run the user's `ls` command. Nice!

## Containerization 

There's a big problem however - once the user's program runs it is running in the same host environment as our `keksule` program, with no process or resource isolation. We can run the user's commands, but we can't run them safely, or ensure that they do not interfere with the rest of the system. How do we do this?

The execvp call replaces our keksule program. To manage the container environment, our keksule process needs to remain running while the user's command executes in a separate process. 

Move on to the next part for this exciting step! 
[Next]()