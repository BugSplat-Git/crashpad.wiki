Welcome to the crashpad wiki!

## Android

1. Install Android-NDK 27 via the SDK Manager in Android Studio
2. Install curl with Homebrew, see [relevant Chrashpad-dev comment](https://groups.google.com/a/chromium.org/g/crashpad-dev/c/1-QgplOJnw8/m/XENEU8eECgAJ).
3. Generate a new config that statically links libstdc++ and uses libcurl for networking

```sh
gn gen out/arm64-v8a --args='target_os="android" target_cpu="arm64" android_ndk_root="[Path to Android SDK]/ndk/27.2.12479018" android_api_level=21 extra_cflags="-I/opt/homebrew/Cellar/curl/8.12.1/include" extra_ldflags="-static-libstdc++" crashpad_http_transport_impl="libcurl"'
```

4. Find copies of libcurl.so for each supported Android ABI (TODO BG link)
5. Copy `libclient.a`, `libcommon.a`, `libbase.a`, `libutil.a`, `libcrashpad_handler.so`, `libcurl.so` and all Include files to [bugsplat-android](https://github.com/BugSplat-Git/bugsplat-android)


[how-to-build-crashpad-android-1.pdf](https://github.com/user-attachments/files/18900114/how-to-build-crashpad-android-1.pdf)

[how-to-build-crashpad-android-2.pdf](https://github.com/user-attachments/files/18900113/how-to-build-crashpad-android-2.pdf)

[how-to-build-crashpad-android-3.pdf](https://github.com/user-attachments/files/18900157/how-to-build-crashpad-android-3.pdf)


