## Gradle importing

Firstly you need a shadow plugin to shade the API into your plugin:

Note: If you already have a shade plugin setup, then jump to the last 2 code blocks they are all that matter to you.

```gradle
plugins {
    id 'java' // You should already have this
    id "com.github.johnrengelman.shadow" version "7.1.2"
}
```

After this, you need to setup shadowJar task, this snippet can be put anywhere into your build.gradle:

```gradle
shadowJar {
    archiveBaseName.set('JarNameYouWant')
}
```

Next, you need to import the JitPack repository, this snippet can be put anywhere in your build.gradle
```gradle
allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
    }
}
```

From here, you then need to add the Dependency into your dependencies:

```gradle
dependencies {
    . . .
    implementation 'com.github.Burchard36:BurchAPI:2.1.7'
}
```

Then after you do this, simply run the `shadowJar` task and use the jar with BurchAPI shaded in! (It will be the name of the name your set in the shadowJar task)