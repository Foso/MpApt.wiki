Inside the project folder run:
* <kbd>./gradlew :annotations:publishToMavenLocal</kbd>
* <kbd>./gradlew :kotlin-plugin:build</kbd>
* <kbd>./gradlew :kotlin-compiler-native-plugin:build</kbd>

I haven't added the MacOS targets for the annotations module. You need to add the target in build.gradle if you want build to build them.