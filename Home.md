# Cornowser Prebuilts
This repository is intended to be used with Android platform source.

# Including Cornowser in your ROM
If you build from source, use this guide to include it in your ROM!

Add this repository to your manifest with your preferred version:

```
<project name="xdevs23/android_packages_apps_CornowserPrebuilts" path="packages/apps/CornowserPrebuilts" remote="github" revision="1.0.7.8" /> <!-- Specify the version -->
```

If you want always the latest version:

```
<project name="xdevs23/android_packages_apps_CornowserPrebuilts" path="packages/apps/CornowserPrebuilts" remote="github" revision="mainstream" />
```
As the update package is always pulled from that branch, you will be up-to-date.

Then you need to add `Cornowser` to your `packages.mk` in your vendor tree like:
```
PRODUCT_PACKAGES += Cornowser
```