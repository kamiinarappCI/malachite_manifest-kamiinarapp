Simple clone

```
git clone --depth=1 https://github.com/kamiinarappCI/malachite_manifest-kamiinarapp.git -b avium-17.2 .repo/local_manifests
```
Then
```
repo sync -c --no-clone-bundle --no-tags --optimized-fetch --prune --force-sync -j$(nproc --all)
```
