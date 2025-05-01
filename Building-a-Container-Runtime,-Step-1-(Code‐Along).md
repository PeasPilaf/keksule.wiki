Hey developers! I know you live and breathe containers. They package our Node.js, Python, Go, or PHP apps into neat, portable units, saving us from "it works on my machine" headaches. But have you ever peeked behind the curtain? What exactly *is* a container? Is it a tiny virtual machine, or something else?

The truth is, containers aren't full virtual machines. At their core, they're just ordinary Linux processes that have been given superpowers of isolation and resource management by the operating system kernel.

Excitingly, I'm starting a brand new code-along series where I'll build a simplified **OCI (Open Container Initiative) compliant container runtime** from scratch, using C! Don't worry if C isn't your primary language. I'll explain the core concepts step-by-step, focusing on *what* the code does from a systems perspective, not complex C syntax. The full code for each step is available in the GitHub repository, so you can follow along, compile, and experiment yourself.

You can find the code for this first post here:
**[https://github.com/PeasPilaf/Capsule-Container-Runtime/tree/main](https://github.com/PeasPilaf/Capsule-Container-Runtime/tree/main)**

Let's call our project `keksule` (a playful name for "capsule").

### Step 0: Code

Before we dive into the code snippets here, head over to the GitHub repo. Clone it. Each step I discuss corresponds to a branch (`keksule/feature/...` or `keksule/reorg/...`). Inside each folder, you'll typically find `podman.c` (I really like Podman <3) and maybe some headers. There's often a `README.md` explaining how to build and run *that specific step's code*. **This blog post is your conceptual guide; the repo is where you'll find the actual code to compile and run.** [I was lazy and named the initially committed files `podman.c`, but this is of course not Podman, so later commits have the code reorganized into a `main.c` and `capsule.c`/`capsule.h` files.]

**Important:** Many steps involving Linux namespaces require root privileges, so you'll often need to use `sudo` to run the compiled programs.

### Step 1: Just Planning the Command (branch `feature/first-exec`)

Every journey starts with a plan. My first version of `keksule` (`keksule/tree/feature/first-exec/podman.c`) is just about confirming I correctly receive the command the user wants to run.

Look at the `main` function in `feature/first-exec/podman.c`. It mainly checks if I was provided with command-line arguments and then simply prints them out.

```c
// keksule/tree/feature/first-exec/podman.c (Simplified snippet)
int main(int argc, char *argv[]) {
    // ... basic argument check ...

    printf("running: %s", argv[1]); // argv[1] is the command
    for (int i = 2; i < argc; i++) {
        printf(" %s", argv[i]); // argv[2] onwards are the args
    }
    printf("\n");

    // I don't actually run the command yet!
    return 0; // Program exits immediately after printing
}
```

**Try it:** Compile and run `sudo ./podman /bin/ls -l /tmp`.
**Outcome:** You'll just see the line `running: /bin/ls -l /tmp`. My `keksule` is confirming its instructions but doing nothing else.

### Step 2: Executing the Command (The Quick Swap) (`feature/actually-exec`)

Okay, printing is boring. Let's actually run the command! The simplest way for a program to run *another* program is to replace itself with it. The `execvp` system call does exactly this.

Modify the `main` function from Step 1 (or look at `keksule/feature/actually-exec/podman.c`). I add a call to `execvp` right after parsing the arguments.

```c
// keksule/tree/feature/actually-exec/podman.c (Simplified snippet)
#include <unistd.h> // for execvp
// ... other includes ...

int main(int argc, char *argv[]) {
    // ... basic argument check ...

    printf("running: %s ...\n", argv[1]); // Still shows intent

    // Replace the current process with the target command!
    execvp(argv[1], &argv[1]);

    // execvp only returns if an error occurred
    perror("execvp failed");
    exit(EXIT_FAILURE); // Exit my program with an error status
}
```

**Try it:** Compile and run `sudo ./podman /bin/ls -l /tmp`.
**Outcome:** You'll see the "running:" line, and then the *output* of the `ls -l /tmp` command appears. My `keksule` program is gone, replaced entirely by `/bin/ls`.

**Problem:** While it runs the command, my `keksule` program *vanished*. A container runtime needs to *manage* the container process – track its PID, wait for it to exit, report its status, and eventually add isolation. I can't do any of that if my process is replaced!

### Step 3: Running the Command (While Staying Alive) (`feature/fork-a-child`)

To manage the container process, my `keksule` needs to create a *new, separate process* to run the command, while the original `keksule` process stays alive. This is the classic Unix `fork()` followed by `exec()`.

Look at the code in `keksule/tree/feature/fork-a-child/podman.c`.

*   `fork()`: Splits the current process into two nearly identical copies: the "parent" and the "child".
*   In the **child** process (where `fork()` returns 0), I call `execvp` to replace it with the target command.
*   In the **parent** process (where `fork()` returns the child's PID), I call `waitpid()` to pause and wait for that specific child process to finish.

```c
// keksule/tree/feature/fork-a-child/podman.c (Simplified snippet)
#include <unistd.h> // fork, execvp
#include <sys/wait.h> // waitpid
// ... other includes ...

int main(int argc, char *argv[]) {
    // ... basic argument check ...

    printf("[Parent:%ld] Forking process to run: %s ...\n", (long)getpid(), argv[1]);

    pid_t child_pid = fork(); // Create a child process!

    if (child_pid == -1) {
        perror("[Parent] fork failed"); // Error occurred
        exit(EXIT_FAILURE);
    } else if (child_pid == 0) {
        // --- This is the child process ---
        printf("[Child:%ld] Executing command: %s\n", (long)getpid(), argv[1]);
        execvp(argv[1], &argv[1]); // Replace the child with the target command
        perror("[Child] execvp failed"); // Only if execvp failed
        _exit(EXIT_FAILURE); // Child exits cleanly if exec fails
    } else {
        // --- This is the parent process ---
        printf("[Parent:%ld] Waiting for child process (PID: %ld)...\n", (long)getpid(), (long)child_pid);
        int status;
        waitpid(child_pid, &status, 0); // Parent waits for the specific child
        printf("[Parent:%ld] Child finished.\n", (long)getpid());
        // Parent can now inspect 'status' to see how the child exited
    }
    printf("[Parent:%ld] Exiting.\n", (long)getpid());
    // Parent exits, potentially reporting the child's exit status
    return 0;
}
```

**Try it:** Compile and run `sudo ./podman /bin/ls -l /tmp`.
**Outcome:**
1.  You'll see the parent's PID and "Forking...".
2.  You'll see the child's PID and "Executing...".
3.  The output of `ls -l /tmp` appears.
4.  Finally, you'll see the parent's PID and "Child finished", followed by the parent exiting.

Now, my `keksule` program stays alive as the parent, launches the command in a child, and waits for it. This is the fundamental pattern for managing other processes, which is essential for a container runtime.

**Still missing:** There is absolutely *no* isolation yet. The `/bin/ls` command running in the child process sees the exact same filesystem, network interfaces, process list, etc., as the parent `keksule` process.

### Step 4: The First Glimpse of Isolation: `clone()` and UTS Namespace (`feature/clone_newuts`)

Simply `fork()`ing copies everything, including the parent's system view. To create isolation, I need to use Linux Namespaces. These are kernel features that partition global system resources (like the list of processes, the filesystem mount points, the network stack, etc.). When a process is given a *new* namespace, it sees a different version of that resource.

Instead of `fork()`, which copies namespaces, I use `clone()`. `clone()` is like a more powerful `fork()` that lets you specify *which* namespaces you want the new child process to get a *new* copy of.

My next step (`keksule/tree/feature/clone_newuts/podman.c`) uses `clone()` with the `CLONE_NEWUTS` flag. The UTS namespace isolates the system's hostname and NIS domain name.

This step also introduces a common container runtime pattern: the **shim and init process**. The process created by `clone` doesn't run the final command immediately. It runs a small "shim" function that quickly *re-executes* the `keksule` binary itself, but with a special command-line argument like `"init"`. The `main` function, when it sees `"init"`, then calls a separate `container_init` function. This `container_init` function runs *inside the new namespace* and performs setup tasks (like setting the hostname) *before* finally executing the user's command.

Look at `keksule/tree/feature/clone_newuts/podman.c`. Notice:

*   The `CLONE_NEWUTS` flag used in the `clone` call in `main`.
*   The `child_shim_func` that prepares a new `argv` array (including `"init"`) and calls `execve("/proc/self/exe", ...)` (re-executing the same binary).
*   The check in `main` for `argv[1] == "init"` to jump to the `container_init` function.
*   The `container_init` function, which uses `sethostname` *inside* the new UTS namespace.

```c
// keksule/tree/feature/clone_newuts/podman.c (Simplified snippets)
#include <sched.h> // for clone, CLONE_NEWUTS
#include <string.h> // for strlen, strcmp
// ... other includes ...

// Flag for UTS namespace isolation + signal parent on exit
#define CLONE_FLAGS (CLONE_NEWUTS | SIGCHLD)
#define CONTAINER_HOSTNAME "container-1"

// Function run immediately after clone()
static int child_shim_func(void *arg) {
    // ... code to build new_argv = ["/proc/self/exe", "init", original_command, ...] ...
    printf("[Shim:%ld] Executing 'init' phase via /proc/self/exe...\n", (long)getpid());
    execve("/proc/self/exe", new_argv, environ); // Replace shim with keksule init
    perror("[Shim] execve failed");
    _exit(EXIT_FAILURE);
}

// Function run when keksule is called with "init" argument
static int container_init(char *program_name, char *const command_argv[]) {
    printf("[Init:%ld] Running inside container namespace\n", (long)getpid());

    // Set the hostname - this call is isolated to this new UTS namespace!
    if (sethostname(CONTAINER_HOSTNAME, strlen(CONTAINER_HOSTNAME)) == -1) {
        perror("[Init] sethostname failed");
        return EXIT_FAILURE;
    }
    printf("[Init:%ld] Hostname set to '%s'.\n", (long)getpid(), CONTAINER_HOSTNAME);

    // Finally, run the user's command
    printf("[Init:%ld] Executing final command: %s\n", (long)getpid(), command_argv[0]);
    execvp(command_argv[0], command_argv);
    perror("[Init] final execvp failed");
    return EXIT_FAILURE;
}

int main(int argc, char *argv[]) {
    // Check if I was called with the "init" argument (after self-exec)
    if (argc > 1 && strcmp(argv[1], "init") == 0) {
        if (argc < 3) { /* usage error */ }
        // Run the init phase setup
        exit(container_init(argv[0], &argv[2])); // Pass command and args
    }

    // --- This is the original parent process (create phase) ---
    // ... basic usage checks ...
    printf("[Parent:%ld] Starting container setup...\n", (long)getpid());
    // ... allocate stack for the child (clone needs its own stack) ...

    int clone_flags = CLONE_FLAGS; // CLONE_NEWUTS | SIGCHLD
    // Create the child process using clone, running child_shim_func
    pid_t child_pid = clone(child_shim_func, stack_top, clone_flags, argv);

    // ... error handling for clone ...
    printf("[Parent:%ld] Cloned shim process with PID: %ld\n", (long)getpid(), (long)child_pid);

    // --- Parent Waits ---
    // ... waitpid(child_pid, &status, 0) for the shim process ...
    // ... free allocated stack ...
    // ... report exit status ...
    return 0; // Or child's exit status
}
```

**Try it:** Compile and run `sudo ./podman /bin/bash`. Inside the new bash shell, run the command `hostname`.
**Outcome:**
1.  You'll see output from the parent, shim, and init phases.
2.  Inside the bash shell, the `hostname` command will print `container-1`.
3.  Open *another* terminal on your host machine and run `hostname`. It will show your *actual* host's hostname.

I've successfully isolated the hostname using the UTS namespace! The shell running inside my `keksule` container sees a different hostname than the rest of the system.

### Step 5: Isolating the Process List: PID Namespace (`feature/clone_newpid`)

Having a separate hostname is cool, but a truly isolated environment needs its own view of processes. Currently, if you run `ps aux` inside my `container-1` shell, you'll see *all* the processes running on the host machine.

I fix this by adding the `CLONE_NEWPID` flag to my `clone()` call.

Look at the code in `keksule/tree/feature/clone_newpid/podman.c`. The main difference from Step 4 is the `CLONE_FLAGS` definition.

```c
// keksule/tree/feature/clone_newpid/podman.c (Simplified snippet)
// ... includes ...

// <<< CHANGE: Added CLONE_NEWPID flag >>>
#define CLONE_FLAGS (CLONE_NEWPID | CLONE_NEWUTS | SIGCHLD)

// child_shim_func and container_init functions are largely the same,
// but print messages will show the new PID within the namespace.

static int container_init(char *program_name, char *const command_argv[]) {
    // getpid() here will return 1 because it's the first process in the new PID namespace
    printf("[Init:PID %ld] Running container_init (My Parent PID according to namespace: %ld)\n", (long)getpid(), (long)getppid());

    sethostname("container-1", strlen("container-1")); // Still set hostname (UTS)

    printf("[Init:PID %ld] Executing final command: %s\n", (long)getpid(), command_argv[0]);
    execvp(command_argv[0], command_argv); // Run the user's command
    // ... error handling ...
}

int main(int argc, char *argv[]) {
    // ... check for "init" phase ...

    // --- Parent (create phase) ---
    // ... allocate stack ...
    int clone_flags = CLONE_FLAGS; // Now includes CLONE_NEWPID!
    // Create the child process using clone with the new flags
    pid_t child_pid = clone(child_shim_func, stack_top, clone_flags, argv);
    // ... error handling, parent waits ...
    return 0;
}
```

**Try it:** Compile and run `sudo ./podman /bin/bash`. Inside the new bash shell:
1.  Notice the log messages from the "init" phase – they should now show `[Init:PID 1]`.
2.  Run `echo $$`. It should print `1`. You are now PID 1 *inside this container's PID namespace*!
3.  Run `getppid()`. It might print `0`, as there's no parent outside of this namespace (apart from the init process itself, which is PID 1).
4.  Run `hostname`. It still prints `container-1`.
5.  Run `ps aux`. **It still shows processes from the host!**

**Wait, why does `ps aux` still show host processes after adding `CLONE_NEWPID`?**

This is a critical realization: namespaces isolate *kernel resources*, but they don't automatically change the *filesystem* the process sees. The `ps` command reads process information from the `/proc` filesystem (`/proc/[pid]/status`, `/proc/mounts`, etc.). Even though my process is in a new PID namespace, it's still looking at the *host's* `/proc` filesystem, which lists processes based on their host PIDs.

To fix this, I need two more things (which I'll cover in future posts!):
1.  Isolate the filesystem view using a **Mount Namespace (`CLONE_NEWNS`)**.
2.  Mount a *new*, isolated `/proc` filesystem *inside* the container's root, so `ps` reads the correct information for *that* PID namespace.

### Step 6: Organizing for the Future (`reorg/split-main`, `main`)

The final set of examples in the repo (`keksule/reorg/split-main` and `keksule/main`) don't add new namespaces but focus on code structure. As my runtime grows, putting everything in `main.c` becomes messy.

The core logic for creating the container process (`clone`, stack allocation, shim), and waiting for it (`waitpid`, stack cleanup) is moved into a separate library (`libcapsule.c` and `libcapsule.h`). The `main.c` becomes much simpler, handling command-line parsing and calling the appropriate library functions (`create_container_argv`, `init_container`, `wait_container`).

Look at the code in `keksule/main/src/`. Notice how `main.c` delegates the heavy lifting to `libcapsule.c`. This will allow me to simply use `libcapsule` as an embedded library, without necessarily needing the command-line interface provided by `main.c`. Also, it will make adding features necessary for OCI compliance much easier, as I go along.

**Try it:** Compile and run the code from `keksule/main/` (follow its `README.md`). Run `sudo ./podman /bin/bash` and test `hostname` and `echo $$`.
**Outcome:** The behavior is identical to Step 5 (isolated UTS and PID, but host's `/proc` visible). The change is internal – the code is better organized for adding more features.

### Conclusion: You've Taken the First Steps!

You've just walked through the foundational steps of building a container runtime:
*   Receiving the command.
*   Executing the command (and realizing the need to manage it).
*   Creating a separate process using `fork`.
*   Introducing the power of `clone()` to create namespace isolation.
*   Isolating the hostname (UTS namespace).
*   Isolating the process tree (PID namespace), and understanding *why* you still see host processes (teasing the need for Mount namespaces).
*   Structuring the code with a simple library.

You've touched upon process creation, execution, termination, and the basics of Linux namespaces. This is the bedrock upon which tools like Docker and Podman are built!

This post is just the beginning of my journey. In future installments of this series, I'll continue building my `keksule` runtime by adding more namespaces (Mount, Network, User), implementing features like changing the root mount for the filesystem (`pivot_root`), setting up network interfaces, managing users, and eventually, becoming OCI compliant!

Grab the code from the repo, play with it, and stay tuned for the next steps in my code-along!

**[https://github.com/PeasPilaf/Capsule-Container-Runtime/tree/main](https://github.com/PeasPilaf/Capsule-Container-Runtime/tree/main)**

See you in the next post!