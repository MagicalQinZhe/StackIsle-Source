# StackIsle 1.4.6 (147) iOS host source

Apply the published 1.3.9 patch and the 1.4.6 update in order to the
same pinned DSH Go revision. Run these commands from the root of this repository.

```sh
source_dir="$PWD"
git clone https://github.com/ccch1mneyyy/dsh-Go.git dsh-go
git -C dsh-go checkout --detach bea3883bb0ad668dd75f71c2bef0e7231a090fa5
git -C dsh-go apply "$source_dir/stackisle-ios-1.3.9.patch"
git -C dsh-go apply --check "$source_dir/releases/1.4.6-build147/stackisle-ios-1.4.6-build147.patch"
git -C dsh-go apply "$source_dir/releases/1.4.6-build147/stackisle-ios-1.4.6-build147.patch"
```

See the [repository README](../../README.md) for the iOS workspace and signing
requirements, and the [1.4.6 sandbox source][sandbox] for the matching
Kernarium, Linux, X.Org, and guest component sources.

[sandbox]: https://github.com/MagicalQinZhe/StackIsle-Sandbox-Source/tree/main/releases/1.4.6-build147
