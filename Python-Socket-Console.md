The Python Socket Console allows you to telnet into a running Python application and get a Python prompt.
With this you can inspect data and make calls - it's a tremendous debug and test tool.

# Brief Usage

You have some sort of application written in Python that runs for a significant amount of time.
I've used this pattern in embedded systems where the main program is written in Python and C++;
the main program normally runs whenever the device is on.
Any kind of server would also be a good candidate.
You add the Python Socket Console module to the application
and arrange to have it listen on a programmed port.
Normally for security reasons you would configure it to listen only for connections from localhost.

When you want to interact with the running program,
you use ssh to get a command line on the computer running the program.
Then you telnet to the programmed port on localhost.
Bingo!  You get a Python command prompt with access to the live application's
top level data, classes, and functions!

# Design Decisions

## Threading

There are several different threading patterns one might use for this.
1  Spawn a thread for each console.  Use an additional thread to listen for connections.
1  Use a single thread (and select()) to listen for connections and service all consoles.
1  Use a single thread to listen for a connection and service the console.  Allow only one console at a time.
The module could absorb the calling thread and use it for (at least) the socket listener,
or it could spawn all the threads it needs.

I've used this pattern to great effect many times.
Should this module implement several patterns or should I pick one?
To answer that question I have to consider use cases.
The only use case I can think of that really demands multiple simultaneous socket consoles
occurs when you give a command in one socket console that hangs the console thread.
This leads me to rule out a single thread servicing multiple consoles
on the grounds that it adds complexity without actually solving a known use case.

The one use case is pretty narrow and unlikely.
Therefore I will implement one console at a time, on a single thread.

The module will use the calling thread rather than spawning one of its own.
It is trivial for the caller to spawn the thread if that is desired.

Just to be interesting, I'll factor the module so that it wouldn't be too hard to swap in
a multiple-consoles, thread-per-console implementation.

## Cleanup

I looked at the socketserver module in the Python standard library.
I don't like it because there's no way for an external thread to request that the service shut down.
If you want the application to shut down "cleanly", you make the threads demonic
and end the program.

In this package the API includes a stop function that returns when the service is shut down.
If there's a telnet connection open, it's closed properly (but suddenly, without warning).

There is an ugliness within:  there is no construct for a thread to wait until either I/O is available
or a semaphore/condition variable is triggered.  (That is, no construct portable across Linux and Windows.)
Therefore thread(s) in I/O wait wake up every so often to check whether stop has been requested.
This is a time-honored (i.e. old-fashioned) solution.

I considered these things and found none of them portable between Windows and Linux:
1 Closing the socket from another thread.
1 Using another (local) socket merely to signal the stop.
1 Using kqueue - the right tool for the job.
I have a personal policy that platform-specific code should not be written in Python.
(Once in a while I have to be flexible on this point.)
Anyway, I'm not writing platform-specific code for this module.

## Interactive Console
