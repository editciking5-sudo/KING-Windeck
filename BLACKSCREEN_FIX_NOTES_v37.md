# KING WINDECK 10 v37 – Graphics Presentation Compatibility Notes

This build is based on the complete v36 source archive. The original v36 archive is retained separately as the rollback backup.

## Targeted source changes

- `Texture.copyFromSource()` now checks whether OpenGL ES 3.2 or `GL_EXT_copy_image` is available before calling `glCopyImageSubData`.
- If image-copy support is unavailable or the driver rejects the operation, the renderer attempts a framebuffer-based GPU copy instead of silently leaving the presented image unchanged.
- The framebuffer fallback restores the previous framebuffer and texture bindings and reports a failure to logcat if it cannot copy the image.
- CPU-backed drawable texture uploads now check for `GL_EXT_texture_format_BGRA8888`. Devices without that extension use a BGRA-to-RGBA byte conversion path.

## Preserved

- Existing Wine, DXVK, VKD3D, Vortek, VirGL, Vulkan and OpenGL components.
- Existing AdrenoTools support and driver assets.
- Existing project layout, native libraries, RootFS assets and application resources.
- Existing launcher/logo image assets; no logo files were edited.

## Validation status

- Source archive integrity checked after packaging.
- Logo/resource hashes compared with the v36 base archive.
- The Android Gradle build could not be run in this environment because the Gradle 9.8.2 distribution could not be downloaded (network unavailable).
- No physical-device or SpellForce gameplay test has been performed here. This is a targeted compatibility fallback, not a guarantee that every game's black screen is fixed.
