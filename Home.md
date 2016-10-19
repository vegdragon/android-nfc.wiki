# FAQ

## show more build info
`make showcommands`

# Build NxpNfcProject with androidN
### For Ubuntu14.04
#### Install openjdk-8-jdk
```
$ sudo add-apt-repository ppa:openjdk-r/ppa
$ sudo apt-get update
$ sudo apt-get install openjdk-8-jdk
$ sudo update-alternatives --config java
$ sudo update-alternatives --config javac
$ java -version
``` 

#### NFC Codes Integration: files to be added/modified
```
git add -f frameworks/base/Android.mk
git add -f frameworks/base/core/java/android/nfc/
git add -f packages/apps/Nfc/
git add -f hardware/libhardware/include/hardware/nfc.h
git add -f external/libnfc-nci/
git add -f build/target/product/core.mk
git add -f build/core/tasks/check_boot_jars/package_whitelist.txt 
```
#### Add the following texts at the end of this file:<br>
build/core/tasks/check_boot_jars/package_whitelist.txt
```
##########################
# classes for nfc
com\.nxp\..*
com\.vzw\..*  
```
#### Build the project
```
$ source build/envsetup.sh
$ source build/lunch 18
$ make update-api
$ make -j4
```
### Troubleshooting
#### Build error: Try increasing heap size with java option '-Xmx<size>
```
$ export JACK_SERVER_VM_ARGUMENTS="-Dfile.encoding=UTF-8 -XX:+TieredCompilation -Xmx4g"
$ ./prebuilts/sdk/tools/jack-admin kill-server
$ ./prebuilts/sdk/tools/jack-admin start-server
$ make -j4
```
