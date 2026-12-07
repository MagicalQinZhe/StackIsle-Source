# StackIsle 1.4.9 (149) iOS host source

Follow the [1.4.6 source instructions](../1.4.6-build147/README.md) to check out and
patch DSH Go. Apply this update from the root of the source repository after
applying the 1.4.6 patch.

```sh
git -C dsh-go apply --check "$PWD/releases/1.4.9-build149/stackisle-ios-1.4.9-build149.patch"
git -C dsh-go apply "$PWD/releases/1.4.9-build149/stackisle-ios-1.4.9-build149.patch"
```

See the [sandbox source for build 149][sandbox] for the matching guest desktop
source, Kernarium patch, and Linux AOT inputs. The Flutter version is 1.4.9+149.

[sandbox]: https://github.com/MagicalQinZhe/StackIsle-Sandbox-Source/tree/main/releases/1.4.9-build149
