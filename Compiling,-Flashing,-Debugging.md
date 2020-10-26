Clion was used to try it out.

Clion has some integration with embedded debugging and STM products.  
It generates a CMake config from STM's own configuration.  This was a painless operation.

The GNU Toolchain provides the debugger that connects us over an STLINK2.
Open-OCD xPack provides the backbone of how to talk to our STM32 device.

By default I found I was getting an error like this.
https://stackoverflow.com/questions/48962109/gdb-clion-stm32f4-openocd-gdb-error-truncated-register-16-in-remote-g

Changing the debugger to the one suggested from the GNU Toolchain allowed me to connect and apply a breakpoint immediately.  Hurray. 