# WPR :: Building moments

## Dependencies

- Beside submodules included in this repostiory, this application depends on these native DLLs (please check the forks of those repository on this same account):
    * FNA3D
    * FAudio
    * libtheorafile
   
## Building notes
 
### Desktop

- Build these libraries and place them under the same folder as the executable
- Place FFMPEG executable (you can download from their website or make a custom version with WMA->OGG conversion supported)

### Android

- Clone [WPRNativeBuild](https://github.com/8212369/WPRNativeBuild)
- Go to the cloned folder, edit the build.bat **ANDROID_TOOLCHAIN** to point to your Android SDK CMake toolchain file.
- Run the build.bat. The built libraries will be emitted in the Source/lib folder, categorized by architectures
- Copy all the architecture folders to WPR root/UI/WPR.UI.Android/Libraries.
- Download ffmpeg-kit JARs **(use nightly)**, extract the JARs and copy native .so to *Libraries* folder of WPR.UI.Android
- Optional: you can also add Vulkan validation to the Libraries folder to enable validation layers.