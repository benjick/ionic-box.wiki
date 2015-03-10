### Errors

###### ERROR : No emulator images (avds) found
Run `adb-restart` and make sure USB debugging is allowed on your phone

###### Error: ANDROID_HOME is not set and "android" command not in your PATH.
run `source ~/.bashrc` to load PATHs if this failed

###### [apkbuilder] keytool error: java.io.FileNotFoundException:/home/vagrant/.android/debug.keystore (Permission denied)
sudo chown -R vagrant:vagrant ~/.android/