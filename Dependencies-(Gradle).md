## Add dependency

Add the following repository:
```kotlin
repositories {
    jcenter()
}
```

Now add the dependencies you need:
```kotlin
dependencies {
    // you will always need the following dependency:
    implementation("net.axay:simplekotlinmail-core:1.0.0")

    // if you want to send emails:
    implementation("net.axay:simplekotlinmail-client:1.0.0")
    // if you want to receive emails:
    implementation("net.axay:simplekotlinmail-server:1.0.0")
}
```