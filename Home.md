Welcome to the crashpad wiki!

## Android

1. Install Android-NDK 27 via the SDK Manager in Android Studio
2. Install curl with Homebrew, see [relevant Chrashpad-dev comment](https://groups.google.com/a/chromium.org/g/crashpad-dev/c/1-QgplOJnw8/m/XENEU8eECgAJ).
3. Generate a new config that statically links libstdc++ and uses libcurl for networking

```sh
gn gen out/arm64-v8a --args='target_os="android" target_cpu="arm64" android_ndk_root="[Path to Android SDK]/ndk/27.2.12479018" android_api_level=21 extra_cflags="-I/opt/homebrew/Cellar/curl/8.12.1/include" extra_ldflags="-static-libstdc++" crashpad_http_transport_impl="libcurl"'
```

4. Run the build

```sh
ninja -C out/arm64-v8a
```

5. You'll see a build error. 

```
/bin/sh: /Users/bobby/Library/Android/sdk/ndk/27.2.12479018/toolchains/llvm/prebuilt/darwin-x86_64/bin/arm-linux-androideabi-ar: No such file or directory
```

6. In the specified folder, fix the error by copying `llvm-ar` to `arm-linux-androideabi-ar` (or whatever the missing file name is)

```sh
cd /Users/bobby/Library/Android/sdk/ndk/27.2.12479018/toolchains/llvm/prebuilt/darwin-x86_64/bin 
cp llvm-ar arm-linux-androideabi-ar
```

7. Re-run the build
8. Find copies of libcurl.so for each supported Android ABI (TODO BG link)
9. Copy `libclient.a`, `libcommon.a`, `libbase.a`, `libutil.a`, `libcrashpad_handler.so`, `libcurl.so` and all Include files to [bugsplat-android](https://github.com/BugSplat-Git/bugsplat-android)


### LLM Chats

[how-to-build-crashpad-android-1.pdf](https://github.com/user-attachments/files/18900114/how-to-build-crashpad-android-1.pdf)

[how-to-build-crashpad-android-2.pdf](https://github.com/user-attachments/files/18900113/how-to-build-crashpad-android-2.pdf)

[how-to-build-crashpad-android-3.pdf](https://github.com/user-attachments/files/18900157/how-to-build-crashpad-android-3.pdf)


