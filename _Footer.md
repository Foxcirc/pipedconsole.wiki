# Additional Information

Creating a new `Console` **will create a new seperate process**. That means you will
see a "console_worker" process in your task manager. That process is just the console
listening for commands to execute.

In order to interface to a console-worker process using another language etc. you can
manually launch it and then connect to the named pipe wich is created. For more
information about this see the `worker` documentation.