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

<!-- Do not modify this section by hand. The patch list is generated when release.yml creates a new release.
     
     This section shows one row for each app. The details of each patch are in PATCHES.md,
     which is generated at the same time.

     If you wish to manually keep this list updated then remove the PATCHES_START and PATCHES_END 
     comment blocks entirely. -->

#### A list of your patches will automatically be shown here after your first patches release is created.

&nbsp;

## 🚀 Development and releases

- All development happens on `dev`; stable releases are created only after merging `dev` into `main`.
- GitHub Actions (`release.yml`) performs the Gradle build, patch-list generation and release publishing. Do not create or upload releases manually.
- Use [semantic commit](https://kapeli.com/cheat_sheets/Semantic_Commits.docset/Contents/Resources/Documents/index) messages: `feat:`, `fix:`, `perf:`, `bump:` or `chore:`.
- `feat:` and `perf:` / `fix:` / `bump:` commits create a pre-release from `dev`; stable releases come from `main`.
- Users can test pre-releases by enabling `pre-release` for this source in Morphe Manager.
- Release signing uses `morphe-signing.pub` in the repository and the `MORPHE_SIGNING_KEY` Actions secret. The private key is never committed and is gitignored.
- Do not manually edit generated files: `patches-list.json`, `patches-bundle.json`, `PATCHES.md` or `CHANGELOG.md`.

🎉 Patches are built and published by GitHub Actions.

## 🧑‍💻 Dev usage

To develop and release your Patches using this template:

- **Make all changes to the `dev` branch.**
- For local development work build your patches using the gradle task `./gradlew buildAndroid` to generate the mpp file found in `patches/build/libs/patches-*.mpp`. Apply your patches locally using Morphe Desktop tool like any other patch bundle.
- Always use [Semantic commit](https://kapeli.com/cheat_sheets/Semantic_Commits.docset/Contents/Resources/Documents/index) messages for commits. To keep it simple use only 3 commit message types: 
  - `feat: Added a new feature`
  - `fix: Some problem now fixed`
  - `chore: Random change you do not want in the user facing changelog`
- Commits of `fix:` and `feat:` will automatically generate new pre-releases and `chore:` will not create a new release.
- Users can apply your dev branch releases by enabling `pre-release` in Morphe Manager patch sources.
- When your dev branch is ready, and you want a stable release, merge dev branch to main (do not squash, and only merge).
- **Always use semantic release (release.yml)**. Do not manually upload or create releases by hand
  because many files must be updated and release.yml handles everything.

## 🤓 Tips
- See the [patcher documentation](https://github.com/MorpheApp/morphe-patcher/blob/main/docs/1_patcher_intro.md) for more examples of creating patches and fingerprints.
- Do not use AI to create new release scripts. The `release.yml` here already handles everything.
  If you need something custom with your releases then modify the existing `release.yml`
  and `.releaserc` instead of writing everything new from scratch.
- Do not manually edit or manually commit any generated files such as: `patches-list.json`,
  `patches-bundle.json`, `PATCHES.md`, `CHANGELOG.md`.  These files will be automatically updated by `release.yml`.
- Do not force push any semantic release commits as that will break all future releases.
  If you need to fix a broken release, it's always easiest to create a new release instead of 
  fixing an existing release.


## 🤖 AI issue triage

The [Issue triage](.github/workflows/issue_triage.yml) GitHub Action uses a free [OpenRouter](https://openrouter.ai)
AI model to help with new issues:

- It rewrites titles that do not match the issue text, as `bug:`, `feat:` or `question:`.
- It closes issues without enough information to act on, and asks the author for the missing details.
  When the author then edits the issue or replies, it is checked again, and reopened if there is enough
  information. This happens at most 2 times (`MAX_RECHECKS` in [triage.js](.github/scripts/issue-triage/triage.js)).
  Issues with logs, screenshots or other attachments are never closed.

### Setup

1. Create an [OpenRouter](https://openrouter.ai) account, then create an [API key](https://openrouter.ai/settings/keys).
2. In your repo, open Settings > Secrets and variables > Actions, and add the key as a **secret** named `OPENROUTER_API_KEY`.
3. Check that issues are enabled in Settings > General > Features.

Without the key, no issue is changed and each run only logs a warning. If you do not want AI triage, turn the
action off in the Actions tab > Issue triage > "..." menu > Disable workflow.

### Options

All are optional repository **variables** (Settings > Secrets and variables > Actions > Variables):

| Variable | Description |
|---|---|
| `OPENROUTER_MODEL` | The [model](https://openrouter.ai/models?q=free) to use. To add fallbacks, separate multiple models with commas. The default models are listed in `DEFAULT_MODELS` of [triage.js](.github/scripts/issue-triage/triage.js). |
| `ISSUE_TRIAGE_MODE` | Set to `dry-run` to only show the planned changes in the summary of each run. The AI is still used. |
| `ISSUE_TRIAGE_INCLUDE_MAINTAINERS` | Set to `true` to also triage issues of the repo owner, members and collaborators, which are skipped by default. Useful for testing. |

To triage an issue again, such as after a failed run, use Actions > Issue triage > Run workflow.

### Limits and privacy

- OpenRouter [limits free models](https://openrouter.ai/docs/api/reference/limits) to 20 requests per minute and
  50 per day, or 1000 per day after buying at least $10 of credits. An issue normally uses one request,
  plus one for each time it is checked again. Failed requests are retried with the fallback models.
- Free models come and go. If runs start to fail, set `OPENROUTER_MODEL` to another model.
- The text of issues is sent to OpenRouter and to the provider of the model, which may log it or use it
  for training. Your OpenRouter [privacy settings](https://openrouter.ai/settings/privacy) must allow the
  providers of the free models.


<!-- The patches end tag is intentionally placed here so the first release will clean up 
     this readme of all developer instructions above. -->
<!-- PATCHES_END -->

### 🛠️ Building locally

- Run `./gradlew buildAndroid`
- The built patches .mpp file is found in `patches/build/libs/patches-*.mpp`
- Patch the mpp file using [Morphe-Desktop](https://github.com/MorpheApp/morphe-desktop)
  like any other patch bundle.

See the [Morphe documentation](https://github.com/MorpheApp/morphe-documentation) for more information.

## 📜 License

Google Phone Enhancement Patches are licensed under the [GNU General Public License v3.0](LICENSE)
