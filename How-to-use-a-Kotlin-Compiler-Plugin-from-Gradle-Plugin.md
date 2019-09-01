* You can find example code here:
[Gradle Plugin](https://github.com/Foso/MpApt/tree/master/buildSrc)

1) Create a usual Kotlin-Jvm project
2) Add dependencies:

```groocy
dependencies {
    implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk8"
    compile "org.jetbrains.kotlin:kotlin-gradle-plugin-api:1.3.50"
    compileOnly "com.google.auto.service:auto-service:1.0-rc6"
    kapt "com.google.auto.service:auto-service:1.0-rc6"
}

```




3) Apply the plugins


```kotlin
apply plugin: "java-gradle-plugin"
apply plugin: "kotlin-kapt"
apply plugin: "maven"
```

4) 
Create a class which implements org.gradle.api.Plugin<Project> 
```kotlin
open class MpAptGradlePlugin : org.gradle.api.Plugin<Project> {
    override fun apply(project: Project) {
			//You don't need to do something here
    }
}
```

Create a class which implements KotlinGradleSubplugin
```kotlin
@AutoService(KotlinGradleSubplugin::class) // don't forget!
class MpAptGradleSubplugin : KotlinGradleSubplugin<AbstractCompile> {
 ...
}
```

```kotlin
 override fun apply(...) : List<SubpluginOption>
```
You can return an emptyList() here 

```kotlin
  override fun isApplicable(project: Project, task: AbstractCompile) =
            project.plugins.hasPlugin(MpAptGradlePlugin::class.java)
```
Here you decide when your plugin is applicable.

```kotlin
     override fun getCompilerPluginId(): String = "MpAptPlugin"
```
If you want to pass command line arguments to your compiler plugin the pluginid needs to match with the pluginId in your CommandLineProcessor

```kotlin
    override fun getPluginArtifact(): SubpluginArtifact = SubpluginArtifact(
            groupId = "de.jensklingenberg",
            artifactId = "kotlin-compiler-plugin",
            version = "0.0.1" // remember to bump this version before any release!
    )
```
Here you need to set the correct values of the compiler plugin that you want to start.
You can only start compiler plugins for Kotlin JS/JVM here

```kotlin
   override fun getNativeCompilerPluginArtifact() = SubpluginArtifact(
            groupId = "de.jensklingenberg",
            artifactId = "kotlin-compiler-native-plugin",
            version = "0.0.1" // remember to bump this version before any release!
    )
```
the same as above, but here you can only set Kotlin Native Plugins

5) Add configuration to your build.gradle
```kotlin
  
group = "de.jensklingenberg"
archivesBaseName = "mpapt-gradle"
version = "1.0.0"

install {
    repositories.mavenInstaller {
        pom.artifactId = archivesBaseName
    }
}

gradlePlugin {
    plugins {
        simplePlugin {
            id = "de.jensklingenberg.mpapt" // users will do `apply plugin: "de.jensklingenberg.mpapt"`
            implementationClass = "de.jensklingenberg.mpapt.MpAptGradlePlugin" // entry-point class
        }
    }
}
```

6) Use the install task to create the plugin