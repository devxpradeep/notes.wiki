# JVM architecture: ClassLoader, Heap vs Stack, Metaspace

## ClassLoader Subsystem
Loads .class files into memory, verifies them, and makes them available for execution.
ClassLoader Hierarchy (Delegation Model)

<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/8be2c902-d2a0-429b-9092-2e2b3d8f1c82" />

<html>
<body>
<!--StartFragment--><h3 data-start="885" data-end="905">Key ClassLoaders</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
ClassLoader | Loads
-- | --
Bootstrap | Core Java classes (java.lang.*, java.util.*)
Platform / Extension | JDK extension libraries
Application | Classes from classpath (-cp)
Custom | User-defined loading logic

</div></div><!--EndFragment-->
</body>
</html>



