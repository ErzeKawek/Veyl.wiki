# Veyl

## How to Use

To use Veyl, add this to your build.gradle

```
repositories {

// the rest of your repositories

    maven {
        name = "JitPack"
        url = "https://jitpack.io"
    }
}

dependencies {
    // the rest of your dependencies
    implementation "com.github.ErzeKawek:Veyl:${project.veyl_version}"

}
```

## Supported Versions
Veyl has no intentions of Backporting to Versions Older than 26.3

- 26.3 (Full Support)
- 26.4 (Soon)
