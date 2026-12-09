# StackIsle 1.5.8 (158) iOS host source

Follow the [build 149 source instructions](../1.4.9-build149/README.md) to check out
DSH Go at the pinned revision and apply the previous patches. From the root of
this source repository, apply the build 158 patch.

```sh
git -C dsh-go apply --check "$PWD/releases/1.5.8-build158/stackisle-ios-1.5.8-build158.patch"
git -C dsh-go apply "$PWD/releases/1.5.8-build158/stackisle-ios-1.5.8-build158.patch"
```

The Flutter version is `1.5.8+158`. The App Store archive builds the Runner
workspace in Release with `IPHONEOS_DEPLOYMENT_TARGET=26.0` and the
`DSH_WEBKIT_BROWSER` Swift condition. Use the
[build 158 sandbox source][sandbox] for the corresponding Kernarium and guest
component sources and AOT records.

[sandbox]: https://github.com/MagicalQinZhe/StackIsle-Sandbox-Source/tree/main/releases/1.5.8-build158
