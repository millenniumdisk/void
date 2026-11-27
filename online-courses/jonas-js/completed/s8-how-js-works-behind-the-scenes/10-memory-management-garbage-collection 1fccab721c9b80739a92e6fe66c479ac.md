# 10-memory-management-garbage-collection

variable environment is deleted when execution context is removed from the call stack (the variables also disappears)

global ec never disappears = global variables won’t disappear

heap - automatic garbage collection is used in javascript as memory management

programmers can’t control when the heap memory is cleared by garbage collection

mark and sweep algorithm

mark - mark all objects that are reachable from a root as alive (in the call stack with references to the objects in the heap)

root - starting points to search for alive objects (global ec and other ec of running functions)

alive objects can also be reached by active event listeners or timers or closures (they are also roots)

an object not referenced by anything but is in the heap won’t be marked as alive because it can’t be reached from roots (dead object)

sweep - delete un-marked or unreachable objects and get memory for future use

memory leak - when object is not needed (but are incorrectly still reachable and not being garbage collected) but it can’t be removed to get memory for future use

memory leak source - old and not needed event listeners or timers (ex. a timer creates an object, the object is always reachable unless the programmer actively deletes the timer if they don’t need it anymore so make sure to deactivate timers and event listeners when not needed anymore and also avoid declaring large objects as global objects because they won’t be garbage collected)

closures

prototypal inheritance

event loop

how the dom really works