A frequent use case is to run a handler function after a specified wait time.  For this, the cAwait provides a convenience method

            /** non-blocking wait for a time, then run function in execution thread
             * @param[in] msecs to wait before running hanler
             * @param[in] handler function to run after wait
             */
            void operator()(
                int msecs,
                std::function<void()> handler)
                
This can be used to schedule a periodic regular event, like this

```
void myClass::repeater()
{
   // ... do something ...
   
   // schedule a repeat in 1 second
   await(
       1000,
       [this]
       { repeater(); });
}
```

[Sample application demonstrating one off and periodic timers](https://github.com/JamesBremner/await/blob/main/src/timertest.cpp)