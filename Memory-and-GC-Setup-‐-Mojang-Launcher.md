To set the memory and garbage collector settings in the Mojang/Vanilla launcher, follow these steps:

1. Go to the "Installations" tab
2. Click the ellipsis (...) on the desired installation, then click "Edit"
3. Click "MORE OPTIONS" at the bottom of the settings
4. Add `-Xmx6G -Xms6G -XX:+UseZGC` to the JVM arguments
5. Click "Save"

If you'd like to allocate more or less memory, change both of the 6s in the JVM arguments to the desired value in GB. A minimum of 6 GB is recommended for ZGC. If the JVM arguments input already contains something, it's recommended to just replace it, as some arguments will conflict and crash immediately.

![](https://qimg.techjargaming.com/i/uymWgw8V.png)
![](https://qimg.techjargaming.com/i/hRg1AIjH.png)
![](https://qimg.techjargaming.com/i/m9hwCMON.png)