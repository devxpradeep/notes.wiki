# JVM architecture: ClassLoader, Heap vs Stack, Metaspace

## ClassLoader Subsystem
Loads .class files into memory, verifies them, and makes them available for execution.
ClassLoader Hierarchy (Delegation Model)
`Bootstrap ClassLoader`
   `↑`
`Extension (Platform) ClassLoader`
   `↑`
`Application (System) ClassLoader`
   `↑`
`Custom ClassLoaders`


