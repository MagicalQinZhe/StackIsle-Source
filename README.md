# StackIsle iOS source

[StackIsle 1.6.0 (160) iOS host source](releases/1.6.0-build160/)

[StackIsle 1.5.8 (158) iOS host source](releases/1.5.8-build158/)

[StackIsle 1.4.6 (147) iOS host source](releases/1.4.6-build147/)

栈屿 StackIsle iOS **1.3.9 (139)** 基于 DSH Go。此仓库提供 iOS 宿主应用源码变更、固定的上游提交以及许可声明。

StackIsle **1.3.9 (139)** is derived from DSH Go. This repository provides the iOS host application changes, a pinned upstream source revision, and license notices.

## Retrieve the iOS host source

```sh
git clone https://github.com/ccch1mneyyy/dsh-Go.git dsh-go
git -C dsh-go checkout --detach bea3883bb0ad668dd75f71c2bef0e7231a090fa5
git -C dsh-go apply --check ../stackisle-ios-1.3.9.patch
git -C dsh-go apply ../stackisle-ios-1.3.9.patch
```

Open `dsh-go/app/ios/Runner.xcworkspace` in Xcode. The host source includes its Flutter code, native iOS integration and assets. A complete signed build needs the Flutter dependencies, the matching runtime and sandbox build inputs, and your own signing setup.

DSH Go code is licensed under [AGPL-3.0](LICENSE). See the [upstream asset terms](ASSETS.md) and [third-party notices](THIRD_PARTY_NOTICES.md) for separately licensed materials.

[Support and issues](https://github.com/MagicalQinZhe/StackIsle/issues) · [Privacy policy](https://magicalqinzhe.github.io/StackIsle/privacy.html)
