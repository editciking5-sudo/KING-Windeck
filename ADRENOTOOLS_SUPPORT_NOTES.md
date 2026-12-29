# AdrenoTools support update

- The existing ARM64 Vortek renderer binary contains the `adrenotools_open_libvulkan` entry point and the APK already includes the related hook libraries.
- The Vortek configuration exposes the AdrenoTools custom Vulkan driver selector.
- Driver ZIP import now validates the JSON manifest and required `libraryName` file before activation.
- ZIP extraction rejects absolute paths and path traversal, skips symlink entries, and installs into a temporary directory before finalizing.
- Invalid or incomplete packages are rejected with a visible error message.
- `System` remains the default and selects Android's system Vulkan driver.

A successful Gradle build and on-device validation are still required. This environment could not download the Gradle distribution because network DNS was unavailable.
