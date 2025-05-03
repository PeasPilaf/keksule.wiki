Hello & Welcome!

Have you ever set up a container for applications or micro-services? Application Containers are an excellent way of providing
a customized, isolated setup for each of your individual applications, but have you ever wondered how is it that they work?

Many times, I have seen containers described as a "lightweight" VM, and this description isn't only wrong, it's also dangerous.
After i had to delve into the guts of the docker setup at my work, I recently decided to build a small container runtime myself - purely as a learning process. Let's dive in together and see how it is built!

When we do `docker run my-image`, there's a lot of stuff going on behind the scene, but the part we are interested in is the container runtime itself. Docker uses `runc`, which sets up & launches containers for docker, on demand. We will be building this tool.

What we wont be doing today is pulling any images, or building any utilities that do network management or orchestration for containers.

So the goal is:
- We ask for `keksule [our cmd] [our cmd args]`
- `Keksule` sets up a containerised enviornment
- `Keksule` launches the requested command inside the container


Now that we have defined our goal, the important thing is to understand what Containers actually are, especially in the context of GNU/Linux. They're really just a normal linux process. The way they achieve resource isolation is a couple of important Linux kernel features known as
_namespaces_ & _control groups_.

## What are namespaces?

When a linux system first boots, the very first process (PID 1, often called `init`) is launched. This process inherits a global or root view of system resources. Every other userspace process is then a child of this first process, and they either inherit this view or are assigned a different view by the parent process.

The Linux kernel currently supports these namespaces:
- The Unix Timesharing System (UTS) namespace
  - allows the container to have a different hostname than the host system
- The process-id (PID) namespace
  - isolates a process's view of the host system's process tree. A process when put into a new PID namespace,
    thinks that it is PID 1
- The mount (MOUNT) namespace
   - allows us to isolate a process's view of the filesystem
- The inter-process communication (IPC) namespace
   - allows us to isolate a process's view of IPC mechanisms such message queues & shared memory
- The network namespace (NET)
   - isolates a process's view of the network stack, giving it it's own IP routing/network interfaces etc ..
- The user namespace (USER)
   - Gives the new process its own isolated view of user and group IDs
- The cgroups namespace (CGROUPS)
   = We wil cover this later, with cgroups

A process can do either of these things:
- move itself into a new namespace with `unshare()`
- `clone()` a child and move it into a new namepsace
- `fork()` a child with the child inheriting the parent's namespace
- use `setns()` to change into an existing namespace

Each process must be associated with a namespace of each type. We can thus, request the kernel to isolate a child's process view of the system's resources by requesting it be put into a new resource namespace.

## What are cgroups?

Namespaces provide *isolation* of system resources, giving processes their own view of things like the filesystem, processes, or networking. However, they don't limit *how much* of a resource a process can use. This is where **Control Groups (cgroups)** come in.

Cgroups are a Linux kernel feature that allows us to organize processes into hierarchical groups for the purpose of managing and accounting for resource usage. Think of it as a way to set limits, prioritize, or monitor the resources (like CPU time, memory, disk I/O, network bandwidth) consumed by a group of processes.

Key aspects of cgroups:

- **Resource Limiting:** You can set limits on how much CPU, memory, or I/O a group can consume. This prevents one "noisy neighbor" container from consuming all available resources on the host.
- **Prioritization:** You can allocate different shares of resources (like CPU time or disk I/O) to different groups.
- **Accounting:** You can monitor how much resources a group is actually using.
- **Control:** You can freeze or resume groups of processes.

When we set up a container, we use namespaces to give it an isolated view, and we use cgroups to limit and manage the resources available to the process(es) inside that isolated view. This combination of namespaces and cgroups is what makes containers possible – they provide both the illusion of isolation and the actual control over resource consumption.

Now, let's revisit that **cgroups namespace (`CLONE_NEWCGROUP`)** we mentioned earlier. On a regular host system, you can see the entire cgroup hierarchy by looking at the cgroup filesystem, often mounted at `/sys/fs/cgroup`. This shows you *all* the cgroups and *all* the processes on the system organized into these groups.

If a process inside our container (which is already isolated by PID, Mount, etc.) could see this *entire* host cgroup tree, it would kind of break the illusion of isolation. It would see information about processes and resource management groups that are completely unrelated to it and outside its container world.

The `cgroups` namespace fixes this. When a process is put into a new `cgroups` namespace, its view of the `/sys/fs/cgroup` filesystem is filtered. Instead of seeing the *entire* host's cgroup hierarchy, it sees a view where the cgroup it belongs to *within* the host's hierarchy appears as the *root* of its *own* smaller, isolated cgroup tree.

Think of it like this: The host has a giant, complex organization chart for all processes (the full cgroup tree). The `cgroups` namespace gives the process inside the container its *own* simplified organization chart that only shows its immediate group and any subgroups *it* might create, making it seem like its own group is the top level. This makes `/proc/self/cgroup` and `/sys/fs/cgroup` *inside* the container show only relevant information, reinforcing the isolation provided by the other namespaces.

Next step: we start building!

[Next](https://github.com/PeasPilaf/keksule/wiki/Building-Keksule:-Parsing)