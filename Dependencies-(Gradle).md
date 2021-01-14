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
    implementation("net.axay:simplekotlinmail-core:VERSIONHERE")

    // if you want to send emails:
    implementation("net.axay:simplekotlinmail-client:VERSIONHERE")
    // if you want to receive emails:
    implementation("net.axay:simplekotlinmail-server:VERSIONHERE")
    // if you want to use kotlinx.html inside of your email builders:
    implementation("net.axay:simplekotlinmail-html:VERSIONHERE")
}
```

Some dependencies of SimpleKotlinMail depend on slf4j, so you should include a logger like [slf4j-simple](https://mvnrepository.com/artifact/org.slf4j/slf4j-simple).