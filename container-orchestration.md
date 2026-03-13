# Container Orchestration

Container orchestration is the process of managing and coordinating the deployment, scaling, and operation of containerized applications. It involves automating the deployment and management of containers across a cluster of machines, ensuring that they are running efficiently and reliably.

chroot allowed users to isolate a process from the main filesystem by creating a chroot jail that simulated a new root directory.

Namespace is a Linux kernel feature that allows for the isolation of resources such as process IDs, network interfaces, and file systems. This isolation enables multiple processes to run on the same host without interfering with each other.

The linux kernel provides several types of namespaces, including:
1. **PID namespace**: Isolates process IDs, allowing processes in different namespaces to have the same PID without conflict.
2. **Network namespace**: Isolates network interfaces, allowing processes in different namespaces to have their own network stack and IP addresses.
3. **Mount namespace**: Isolates file system mounts, allowing processes in different namespaces to have their own view of the file system.
4. **UTS namespace**: Isolates hostname and domain name, allowing processes in different namespaces to have their own hostname and domain name.
5. **IPC namespace**: Isolates inter-process communication resources, allowing processes in different namespaces to have their own message queues, semaphores, and shared memory.
6. **User namespace**: Isolates user and group IDs, allowing processes in different namespaces to have their own user and group IDs.
7. **Cgroup namespace**: Isolates control groups, allowing processes in different namespaces to have their own view of the cgroup hierarchy.
8. **Time namespace**: Isolates system time, allowing processes in different namespaces to have their own view of the system clock.

Control groups (cgroups) is a Linux kernel feature that allows for the management and allocation of system resources such as CPU, memory, and disk I/O. Cgroups enable administrators to limit the amount of resources that a process or group of processes can consume, ensuring that they do not interfere with other processes on the system. Cgroups can be used to set resource limits, prioritize processes, and monitor resource usage. They are commonly used in container orchestration to ensure that containers do not consume more resources than they are allocated, and to provide isolation between containers running on the same host.

## Running containers

To run industry-standard containers, you can follow the OCI runtime-spec standard instead of using a specific container runtime. This allows you to use any compliant runtime, such as runc, crun, or gVisor, to run your containers. By adhering to the OCI runtime-spec, you can ensure that your containers are portable and can be run on any platform that supports the standard. This approach also allows you to choose the runtime that best fits your needs and requirements, without being tied to a specific vendor or technology.