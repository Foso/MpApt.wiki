# Kotlin Native
* Add this to your gradle.properties file:
<kbd>kotlin.native.jvmArgs=-agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=5006</kbd>

* Create a Remote Run Configuration and add:
<kbd>-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5006</kbd>

to the "Command line arguments for remote JVM"

<p align="left">
  <img src ="https://raw.githubusercontent.com/Foso/MpApt/master/docs/images/KonanDebug.png" height=500 />
</p>

* Run build and wait till the server started
<kbd>./gradlew build</kbd>
<p align="left">
  <img src ="https://raw.githubusercontent.com/Foso/MpApt/master/docs/images/terminaldebugnative.png"  />
</p>

* Now select your remote run configuration and start it in debug mode. The debugger should now stop at your breakpoints.

# Kotlin JVM/JS

* Create a Remote Run Configuration and add:
<kbd>-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5005</kbd>
to the "Command line arguments for remote JVM"

<p align="left">
  <img src ="https://raw.githubusercontent.com/Foso/MpApt/master/docs/images/kotlincompilerdebug.png" height=500 />
</p>

* Run build with the following arguments
<kbd>./gradlew build --no-daemon -Dorg.gradle.debug=true -Dkotlin.compiler.execution.strategy="in-process" -Dkotlin.daemon.jvm.options="-Xdebug,-Xrunjdwp:transport=dt_socket\,address=5005\,server=y\,suspend=n"
</kbd>

* Now select your remote run configuration and start it in debug mode. The debugger should now stop at your breakpoints.
