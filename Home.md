Coinscious Wiki

## Navigation

[Product Architecture](https://github.com/nuvention-web/C-2018/wiki/Product-Architecture)

[Technical Style Guide](https://github.com/nuvention-web/C-2018/wiki/Technical-Style-Guide)

[Pitch User Environment](https://github.com/nuvention-web/C-2018/wiki/Pitch-User-Environment)

## Running on Device

After cloning the repo to local. Run those ionic CLI commands to set up the project. We suggest using `develop` branch.

```
$ git checkout develop
$ sudo npm install -g ionic cordova
$ ionic start
```

Run on your device with these commands:

For Android:
```
$ ionic cordova run android
```

For iOS:

Build the app first:

```
$ ionic cordova build ios
```

Find `Coinscious.xcworkspace` under `<$ProjectRoot>/platforms/ios/`, build and run the app through XCode.

Contact Jianyou Fang `jianyoufang2020@u.northwestern.edu` for support if you find any trouble with running the app.