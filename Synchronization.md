No synchronization is usually required. 

Each blocking wait function runs in its own thread, so if more than one is waiting they should not access the same data without synchronization.  Usually, data does not need to be shared between blocking wait functions.  ( Let me know if you have a use case that seems to need synchronization )

All the event handlers run in sequence in the same thread that called cAwait::run(), so there are no synchronization worries between the jobs.  However the thread that called cAwait::run() blocks.

## Long duration event handlers

If some of the event handlers block for a long duration, compared to others, then by default they will block the fast event handlers running.  This may or may not be what is wanted.  If it is required that the fast handlers run immediatly, no matter if long duration handlers are already running, then the long duration handlers must be spawned in their own threads.  Now you will need to worry about synchronization and the possible impact on overall performance of context switching/