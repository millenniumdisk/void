# 03-execution-contexts-and-the-call-stack

execution context

global execution context - only one exist (for global variables)

only when there is a function call will a new EC be created for the function that was called and the EC is added on top of the current EC in the call stack

when return is encountered, the function is done executing and is wiped from the call stack