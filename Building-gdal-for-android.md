## Other platforms
### mips

```
$NDK_ROOT/build/tools/make-standalone-toolchain.sh --platform=android-9 --install-dir=/Users/jaak/dev/android-9-toolchain-mips --arch=mips --system=darwin-x86_64

export PATH=/Users/jaak/dev/android-9-toolchain-mips/bin:$PATH

LIBS="-lsupc++ -lstdc++"  ./configure --host=mipsel-linux-android --prefix=/Users/jaak/git/gdal/gdal/external/gdal --without-gif --with-threads --with-ogr  --with-geos --with-libz=internal

make clean
make
make install
copy .a file to jni/mips
```

###  x86
```
$NDK_ROOT/build/tools/make-standalone-toolchain.sh --platform=android-9 --install-dir=/Users/jaak/dev/android-9-toolchain-x86 --arch=x86 --system=darwin-x86_64

export PATH=/Users/jaak/dev/android-9-toolchain-x86/bin:$PATH

LIBS="-lsupc++ -lstdc++"  ./configure --host=i686-linux-android --prefix=/Users/jaak/git/gdal/gdal/external/gdal --without-gif --with-threads --with-ogr  --with-geos --with-libz=internal

make clean
make
make install
copy .a file to jni/x86
```

###  armeabi-v7a

```
$NDK_ROOT/build/tools/make-standalone-toolchain.sh --platform=android-8 --install-dir=/Users/jaak/dev/android-8-toolchain-arm --arch=arm --system=darwin-x86_64

export PATH=/Users/jaak/dev/android-8-toolchain-arm/bin:$PATH

CFLAGS="-march=armv7-a -mfloat-abi=softfp" LIBS="-lsupc++ -lstdc++" LDFLAGS='-Wl,--fix-cortex-a8' ./configure --host=arm-linux-androideabi --prefix=/Users/jaak/git/gdal/gdal/external/gdal --without-gif --with-threads --with-ogr  --with-geos --with-libz=internal

make clean
make
make install
copy .a file to jni/armeabi-v7a
```