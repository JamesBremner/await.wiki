# EventServer

Events have a specified delay and duration.  They arrive at random moments, when a handler is scheduled to start after the delay.  Once started the handler finishes after the duration.  The Server casn handle a virtually unlimited nuber of events in delay and in execution simultaineously.

The event arrival is simulated by entering the event specification on the keyboard, name, delay and duration, e.g. "test 4000 2000"

Sample run

```
enter event name, delay and duration ( milliseconds ) e.g. "test 4000 2000"
t1 10000 1000
enter event name, delay and duration ( milliseconds ) e.g. "test 4000 2000"
t2 3000 4000
enter event name, delay and duration ( milliseconds ) e.g. "test 4000 2000"

Thu Jan 27 14:12:31 2022
 t2 handler running

Thu Jan 27 14:12:33 2022
 t1 handler running

Thu Jan 27 14:12:34 2022
 t1 handler finished

Thu Jan 27 14:12:35 2022
 t2 handler finished
 ```
