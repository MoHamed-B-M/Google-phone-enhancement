# Google Phone Enhancement Patches

Morphe patches for Google Phone (`com.google.android.dialer`).

## ❓ About

Independent, toggleable patches for Google Phone that improve in-call and dialer smoothness, shorten incoming-call presentation, apply Material 3-style in-call button treatment, and optionally relax device-feature requirements or redirect manual recording to ShizuCallRecorder.

Supported targets are Google Phone `248.0.1022333004` (standard APK), `248.0.1033038984-downloadable` (non-Pixel), and the experimental `249.0.1032220020-publicbeta-pixel2026` build. All patches declare `minSdk = 30`. Package identity, `InCallService`, telecom registration, provider authorities and default-dialer routing are never changed.

### How to use these patches

Click the button below, or manually add this repository URL to Morphe Manager: https://github.com/MoHamed-B-M/Google-phone-enhancement

<a href="https://morphe.software/add-source?github=MoHamed-B-M/Google-phone-enhancement">
  <img src=".github/assets/add-to-morphe.svg" alt="Add to Morphe" height="48">
</a>

## 🩹 Patches list

<!-- PATCHES_START -->
> **[v1.1.0-dev.1](https://github.com/MoHamed-B-M/Google-phone-enhancement/releases/tag/v1.1.0-dev.1)**&nbsp;&nbsp;&middot;&nbsp;&nbsp;`dev`&nbsp;&nbsp;&middot;&nbsp;&nbsp;**8 patches** across **2 apps**&nbsp;&nbsp;&middot;&nbsp;&nbsp;[Full details](PATCHES.md)

| # | App | Patches | Version | Package |
|---|---|---|---|---|
| 1 | [**Google Phone**](PATCHES.md#google-phone-comgoogleandroiddialer) | 7 | `experimental 249.0.1032220020-publicbeta-pixel2026`, `248.0.1033038984-downloadable`, `248.0.1022333004` | [`com.google.android.dialer`](https://play.google.com/store/apps/details?id=com.google.android.dialer) |
| 2 | [**Google Phone (Morphe clone)**](PATCHES.md#google-phone-morphe-clone-comgoogleandroiddialermorphe) | 1 | — | [`com.google.android.dialer.morphe`](https://play.google.com/store/apps/details?id=com.google.android.dialer.morphe) |
<!-- PATCHES_END -->

### 🛠️ Building locally

- Run `./gradlew buildAndroid`
- The built patches .mpp file is found in `patches/build/libs/patches-*.mpp`
- Patch the mpp file using [Morphe-Desktop](https://github.com/MorpheApp/morphe-desktop)
  like any other patch bundle.

See the [Morphe documentation](https://github.com/MorpheApp/morphe-documentation) for more information.

## 📜 License

Google Phone Enhancement Patches are licensed under the [GNU General Public License v3.0](LICENSE)
