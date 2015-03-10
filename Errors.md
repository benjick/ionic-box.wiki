###### ERROR : No emulator images (avds) found
Run `adb-restart` and make sure USB debugging is allowed on your phone

###### Error: ANDROID_HOME is not set and "android" command not in your PATH.
run `source ~/.bashrc` to load PATHs if this failed

###### [apkbuilder] keytool error: java.io.FileNotFoundException:/home/vagrant/.android/debug.keystore (Permission denied)
`sudo chown -R vagrant:vagrant ~/.android/` and retry

#### Can't install ngCordova
###### ECMDERR Failed to execute "git ls-remote --tags --heads git://github.com/driftyco/ng-cordova.git", exit code of #128
Firewall issue, try `git config --global url."https://".insteadOf git://`