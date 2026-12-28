# KING WinDeck 10 - Black Screen Fix Notes

This maintenance update targets the Winlator/XServer rendering path.

## Changes

- XServerView now requests an EGL config that explicitly supports OpenGL ES 3.0, which is required by the GLSL ES 3.00 shaders. It retries without an alpha channel on EGL stacks that do not expose an RGBA8888 window config.
- GLRenderer now invalidates stale textures, shader programs, vertex buffers, and post-processing framebuffers whenever GLSurfaceView creates a new EGL context. This prevents old GL object IDs from being reused after Android suspends the app or the graphics driver recreates the context.
- Shader uniform locations are resolved against the currently active program instead of relying on cached locations that may belong to a discarded EGL context.

## Preserved

- Application branding and logo assets were not edited.
- Wine, DXVK, Vulkan, OpenGL driver assets, rootfs archives, and container data were not replaced.

## Verification limitation

The source changes and ZIP structure were inspected. An Android Gradle compile could not be completed in this environment because the Gradle distribution could not be downloaded (network DNS unavailable). Runtime verification on a Mali device is still required.
