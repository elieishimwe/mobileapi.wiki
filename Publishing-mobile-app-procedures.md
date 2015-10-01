Welcome to the mobileapi wiki!
Resource : https://app.gistboxapp.com/library/my-gists

1.ionic build android --release


2.
/usr/lib/jvm/java-8-oracle/bin/jarsigner -verbose -keystore transnet.keystore -storepass amakurukisegina3 -keypass amakurukisegina3 /var/www/ecin/platforms/android/ant-build/transnetApp-release-unsigned.apk  ubulwembu -sigalg MD5withRSA -digestalg SHA1

3.
/home/elie/android-sdk/build-tools/19.1.0/zipalign -f -v 4 transnetApp-release-unsigned.apk transnet.apk
