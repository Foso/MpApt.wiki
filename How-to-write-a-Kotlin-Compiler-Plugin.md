# How to write a Kotlin Compiler Plugin

1) Create a normal Kotlin-Jvm Project with Gradle
2) 1)Add the compiler as dependency
   If you want to write a Plugin for JS/JVM compiler, add:
       compileOnly "org.jetbrains.kotlin:kotlin-compiler-embeddable"

    If you want to write a Plugin for Native compiler, add:
        compileOnly "org.jetbrains.kotlin:kotlin-compiler"
2.2) Add AutoService
AutoService will generate the Metainf file for you
  compileOnly "com.google.auto.service:auto-service:1.0-rc6"
    kapt "com.google.auto.service:auto-service:1.0-rc6"
    
    Remember to also add Kapt apply plugin: "kotlin-kapt"
    
2.3) Add maven plugin
apply plugin: "maven"

Add the configuration:

group = "de.jensklingenberg"
archivesBaseName = "kotlin-compiler-plugin"
version = "0.0.1"

install {
    repositories.mavenInstaller {
        pom.artifactId = 'kotlin-compiler-plugin'
    }
}

3) Create a ComponentRegistrar
Create a new Kotlin Class which implements org.jetbrains.kotlin.compiler.plugin.ComponentRegistrar 
The ComponentRegistrar is the first entry class of your compiler plugin
If you are using AutoService add @AutoService(ComponentRegistrar::class)
on top of your class 

  