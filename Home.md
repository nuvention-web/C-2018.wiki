Coinscious Wiki

## Navigation

[Product Architecture](https://github.com/nuvention-web/C-2018/wiki/Product-Architecture)

[Technical Style Guide](https://github.com/nuvention-web/C-2018/wiki/Technical-Style-Guide)

[Pitch User Environment](https://github.com/nuvention-web/C-2018/wiki/Pitch-User-Environment)

## Running on Device

After cloning the repo to local. Run those ionic CLI commands to set up the project. We recommend using `develop` branch.

```
$ git checkout develop
$ sudo npm install -g ionic cordova
$ ionic start
```

Run on your device with these commands:

For Android:
```
$ ionic cordova build android --prod --release
```

For iOS:

Build the app first:

```
$ ionic cordova build ios
```

You may need install cocoapods to install dependencies.

```
$ cd platforms/ios
$ pod install
```

Find `Coinscious.xcworkspace` under `<$ProjectRoot>/platforms/ios/`, build and run the app through XCode.

### Using the app

* Use email `demo@demo.com` and password `demopass` to sign into the app using demo account.
* Use email `user_good` and password `pass_good` to bind bank account.

Or

* Sign up your own account & link bank account.

* Unbind the bank account by tapping on the menu button on the top left corner => Unbind.
* Sign out by tapping on the sign out button on the top right corner.

### Support

Contact Jianyou Fang `jianyoufang2020@u.northwestern.edu` for support if you find any trouble with running the app.