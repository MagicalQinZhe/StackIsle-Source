# StackIsle 1.6.0 (160) iOS host source

Follow the [build 158 source instructions](../1.5.8-build158/README.md)
and apply this update from the root of the source repository.

```sh
git -C dsh-go apply --check "$PWD/releases/1.6.0-build160/stackisle-ios-1.6.0-build160.patch"
git -C dsh-go apply "$PWD/releases/1.6.0-build160/stackisle-ios-1.6.0-build160.patch"
```

The Flutter version is `1.6.0+160`. The Runner release configuration uses
iOS 26.0 as the deployment target and enables the `DSH_WEBKIT_BROWSER`
Swift condition. The iOS runtime specialization sets official model image
defaults while keeping the provider's individual model settings editable.

See the [build 160 sandbox source][sandbox] for the Linux guest and Kernarium
sources and AOT provenance.

[sandbox]: https://github.com/MagicalQinZhe/StackIsle-Sandbox-Source/tree/main/releases/1.6.0-build160
