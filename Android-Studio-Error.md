#### 1. java.lang.String java.io.File.path

```
Unable to make field private final java.lang.String java.io.File.path accessible: module java.base does not "opens java.io" to unnamed module @4486747f
```

Add the following to `org.gradle.jvmargs` in the `gradle.properties` file of the project Gradle:

```
--add-exports=java.base/sun.nio.ch=ALL-UNNAMED \
--add-opens=java.base/java.lang=ALL-UNNAMED \
--add-opens=java.base/java.lang.reflect=ALL-UNNAMED \
--add-opens=java.base/java.io=ALL-UNNAMED \
--add-exports=jdk.unsupported/sun.misc=ALL-UNNAMED
```

#### 2. java.io.File property(org.gradle.api.file.Directory

```
Execution failed for task ':compileDebugJavaWithJavac'.
> Failed to calculate the value of task ':compileDebugJavaWithJavac' property 'options.generatedSourceOutputDirectory'.
   > Querying the mapped value of map(java.io.File property(org.gradle.api.file.Directory, fixed(class org.gradle.api.internal.file.DefaultFilePropertyFactory$FixedDirectory, /Users/leping/Desktop/GDT_unionNormal_Android_SDK_4.531.1401_a306f1949395b82344ecf75731ef8324/Demo/build/generated/ap_generated_sources/debug/out)) org.gradle.api.internal.file.DefaultFilePropertyFactory$ToFileTransformer@19e577b9) before task ':compileDebugJavaWithJavac' has completed is not supported
```

Align the versions of Gradle and Android Gradle Plugin.

<img src="https://github.com/lecepin/android_webview_test/assets/11046969/5d62d69a-60b7-407e-a228-75f9988c59dd" width="600" />

[Detail](https://developer.android.com/build/releases/gradle-plugin#updating-gradle)

<img src="https://github.com/lecepin/android_webview_test/assets/11046969/2d5e9576-cd24-4bc1-8584-ba4cb5f6083e" width="600" />