# KING WINDECK 10 - Graphics Crash / Black Screen Fix Notes

## Changes in this maintenance build

- Added a bounded, failure-safe EGL/GPU information probe. Failed vendor EGL probing now returns safe empty values instead of leaving the caller waiting indefinitely.
- GPU information probing now uses a small pbuffer surface and cleans up EGL resources on success and failure.
- When a custom Vulkan library resolves to `libvulkan_panfrost.so` on a detected Mali GPU, Winlator skips that custom injection and uses Android's system Vulkan loader. This is a targeted workaround for the supplied SIGSEGV report involving `libvortekrenderer.so` and `libvulkan_panfrost.so`.
- Hardened Adrenotools component manifest handling against missing manifests, empty library names, and invalid library paths.
- Switching between the System Vulkan loader and a custom Adrenotools driver now correctly requests a restart.
- Added EGL/OpenGL ES 3.0-compatible surface selection and GL resource invalidation after EGL context recreation to address stale GL handles that can result in a black display.
- GPUImage EGLImage handles are released and recreated after GL context loss.

## Important compatibility note

The Panfrost workaround is deliberately limited to the Mali + Panfrost combination identified in the supplied crash log. It does not claim that Panfrost is universally broken on Mali devices. On affected devices, Android's system Vulkan driver is used instead of the custom Panfrost library.

## Validation status

- ZIP archive integrity and XML parsing can be checked locally.
- A full Android/Gradle compile and on-device game test were not completed in this environment because the Gradle distribution could not be downloaded. Test the APK on the target device before treating this build as production-ready.
