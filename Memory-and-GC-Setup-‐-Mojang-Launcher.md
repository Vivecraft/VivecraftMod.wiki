To set the memory and garbage collector settings in the Mojang/Vanilla launcher, follow these steps:

1. Go to the "Installations" tab
2. Click the ellipsis (...) on the desired installation, then click "Edit"
3. Click "MORE OPTIONS" at the bottom of the settings
4. Add `-Xmx6G -Xms6G -XX:+UseZGC` to the JVM arguments
5. Click "Save"

**If there are any existing arguments such as `-XX:+UseG1GC`, remove those first as they will conflict with the new arguments.** If you'd like to allocate more or less memory, change both of the 6s in the JVM arguments to the desired value in GB. A minimum of 6 GB is recommended for ZGC. If the JVM arguments box already contains some stuff, simply add the above arguments to the end, preceded by a space.

![](https://qimg.techjargaming.com/i/uymWgw8V.png)
![](https://qimg.techjargaming.com/i/hRg1AIjH.png)
![](https://qimg.techjargaming.com/i/m9hwCMON.png)