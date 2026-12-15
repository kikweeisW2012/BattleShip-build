# Linux AppImage fails with `libOpenGL.so.0: cannot open shared object file` (2026-12-15)

**Symptom:** Launching `BattleShip-x86_64.AppImage` exits immediately with:

```
/tmp/.mount_BS.../usr/bin/BattleShip: error while loading shared libraries:
libOpenGL.so.0: cannot open shared object file: No such file or directory
```

**Root cause:** `libultraship/cmake/dependencies/linux.cmake` linked ImGui (and
therefore the game binary) against `${OPENGL_opengl_LIBRARY}` — GLVND's
`libOpenGL.so.0`. CMake's `FindOpenGL` sets that to `libOpenGL.so.0`, which is
on the AppImage excludelist (alongside libGL/libGLX/libEGL), so linuxdeploy
never bundled it. Debian/Ubuntu keep `libOpenGL.so.0` in the optional
`libopengl0` package, so a desktop can run OpenGL games through `libGL.so.1`
yet lack `libOpenGL.so.0`.

**Fix:**
- `libultraship/cmake/dependencies/common.cmake` sets
  `OpenGL_GL_PREFERENCE LEGACY` on Linux before `find_package(OpenGL)`.
  CMake's default GLVND preference (CMP0072 NEW) empties `OPENGL_gl_LIBRARY`
  and makes `OpenGL::GL` pull `libOpenGL.so.0` + `libGLX.so.0`; the LEGACY
  preference maps it to `libGL.so.1`, which every OpenGL-capable Linux
  desktop has and which the AppImage excludelist expects as a system library.
- `libultraship/cmake/dependencies/linux.cmake` now links `OpenGL::GL`
  instead of the raw `${OPENGL_opengl_LIBRARY}` cache variable.
- `scripts/package-linux.sh` fails the package step if the binary still has a
  direct `libOpenGL.so` NEEDED entry, so the problem cannot silently return.

**Workaround for older builds:** install `libopengl0` (Debian/Ubuntu/Mint/Pop)
or the distro package that provides `libOpenGL.so.0`, or use a newer AppImage.
