Processes
*Anything that  the OS allocates resources for 
*Memory address cpu cycle(cpu time),
*Cpu priority ER NI nice value -> you can renice

```


Example to lower the priority of a process
renice 16 -p <PID>
Where <PID> is the process id

Example:  reinice 20 -p 1919

```

*identity: PID (process id)  and user 
```
	Example ps aux | grep term

```
*| pipeline to
*grep is a sorting command



student@mysql-debian:~$ ps aux | grep term
Student    13675 0.2 0.6 412440 27840 ?   S1  13:13 0:1  /usr/lib/gnome-terminal/gnome-terminal-server
|              |                                                           |
|              |                                                           |------- full path of the command that started the
|              |---------process id (PID)
|
|------------This is the user id of the owner of the procell (UID)

Processes are started by other processes

*For a visualization of processes  inheritance/which process started which processes use ‘pstree’

*process permissions to the filesystems are locked down by the user and group permissions, meaning a process only has permissions to the area of the filesystem that the user they are running as has perms to.