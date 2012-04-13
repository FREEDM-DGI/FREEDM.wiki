This article provides a discussion on using various timer settings currently available in the code. The observations here in are based on the experiments run using PSCAD. Discussion of the same under RTDS environment will appear here as observed. To start with, three timer settings proved to be critical in order to avoid crashes running the code:

**PHASE_DURATION** available in FREEDM/Broker/include/CBroker.hpp
This setting determines the duration of each phase before a new phase is scheduled. It is currently set to 50 milliseconds. Extending this duration will not impact the expected result. However, the smaller it is set to, the less task each module gets to perform, resulting in hardly any useful activity of DGI. It is recommended to refer to the real time wiki at https://github.com/scj7t4/FREEDM/wiki/Keeping-It-Real-Time


**LOAD_TIMEOUT** available in FREEDM/Broker/src/lb/LoadBalance.hpp
This setting determines the time period after which the LoadManage() is called; to be precise, the demand states are determined and an according load balancing action is triggered on this timeout. Because the real time scheduler determines when to schedule the LoadBalancing (LB) module, the LoadManage() calls that occur on this timeout are queued and served in the module`s scheduled phase. It is currently set to 5 seconds. Very long delays imply longer duration between successive demand state resets, resulting in extended power migration steps.  

**STATE_TIMEOUT** available in FREEDM/Broker/src/lb/LoadBalance.hpp
This setting determines the time delay for which the SC module is called from LB module to initiate state collection (currently, of gateway values). It is currently set to 15. A smaller timeout will potentially increase the frequency at which the LB module issues StateCollection (SC) requests. Currently, there is no mechanism within state collection to queue up the SC requests when there is an ongoing state collection. Multiple SC requests and are processed and thereby, simultaneous state collection are initiated.

LOAD_TIMEOUT of 1 second and STATE_TIMEOUT of 5 seconds were tested to be the safe minimums (without DGI crash) using PSCAD simulation.
