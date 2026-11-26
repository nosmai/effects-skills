# Nosmai Effects Skills

This repository contains the `nosmai-effects` agent skill for integrating and troubleshooting [Nosmai Effects](https://nosmai.com/docs/effects/) across supported platforms.

## Included skill

```text
skills/
└── nosmai-effects/
    ├── SKILL.md
    ├── versions.json
    ├── scripts/
    │   └── sync_versions.py
    └── references/
        ├── ios.md
        ├── android.md
        ├── flutter.md
        ├── react-native.md
        └── web.md
```

The entrypoint routes an agent to one platform reference and defines shared rules for licensing, lifecycle, protected effect packages, Cloud Filters, security, and verification.

## Install

Clone the repository and copy the skill folder into the skills directory supported by your coding agent. For Codex:

```sh
git clone https://github.com/nosmai/effects-skills.git
mkdir -p ~/.codex/skills
cp -R effects-skills/skills/nosmai-effects ~/.codex/skills/nosmai-effects
```

Restart or reload the agent if it does not discover new skills automatically. Invoke the skill by asking for a Nosmai Effects integration or by naming `$nosmai-effects` explicitly.

## Version policy

SDK versions change independently. The skill requires agents to verify the installed package and the current official release instead of assuming that a version embedded in an old guide is still current.

<!-- BEGIN GENERATED:version-readme -->
The platform references were last verified on 26 November 2026. The generated snapshot below comes from [`skills/nosmai-effects/versions.json`](skills/nosmai-effects/versions.json):

| Platform | Stable | Verified beta |
| --- | --- | --- |
| iOS | `NosmaiCameraSDK` `3.0.7` | [3.0.8-beta.1](https://github.com/nosmai/nosmai_effects_sdk_ios/releases/tag/v3.0.8-beta.1) |
| Android | `nosmai-sdk-3.0.7.aar` | [3.0.8-beta.1](https://github.com/nosmai/nosmai_effects_sdk_android/releases/tag/v3.0.8-beta.1) |
| Flutter | `nosmai_effects_sdk` `2.0.2` | [2.0.3-beta.1](https://github.com/nosmai/nosmai_effects_sdk_flutter/tree/beta/2.0.3-beta.1) (Git dependency) |
| React Native | `@nosmai/react-native-effects-sdk` `2.0.1` | — |
| Web | `@nosmai/web-sdk@1.0.0` on npm | — |
<!-- END GENERATED:version-readme -->

Always check [Nosmai Effects platform support](https://nosmai.com/docs/effects/platform-support/) before publishing version, feature, ABI, or compatibility claims.

## Release version update

Update [`versions.json`](skills/nosmai-effects/versions.json), including `last_verified`, then regenerate every version-aware section:

```sh
python3 skills/nosmai-effects/scripts/sync_versions.py --write --verify-public
python3 skills/nosmai-effects/scripts/sync_versions.py --check
```

The public check compares stable versions against GitHub, pub.dev and npm. It checks the native beta tags and reads the Flutter beta’s package and native dependency versions from one revision of its Git branch. It also checks the published Flutter and React Native packages for their declared requirements. The React Native host supplies its own Android AAR, so verify that dependency in the app. Commit the manifest and generated Markdown together. CI runs these checks on changes and weekly.

## Security

Keep licence keys, proprietary native binaries and licensed `.nosmai` packages out of this repository. Use placeholders and public SDK interfaces in examples.

## Official resources

- [Documentation](https://nosmai.com/docs/effects/)
- [Use with AI](https://nosmai.com/docs/effects/ai-coding-agents/)
- [Live streaming integrations](https://nosmai.com/docs/effects/integrations/live-streaming/)
- [SDK Data Collection](https://nosmai.com/docs/effects/sdk-data-collection/)
- [Android releases](https://github.com/nosmai/nosmai_effects_sdk_android/releases)
- [iOS releases](https://github.com/nosmai/nosmai_effects_sdk_ios/releases)
- [Flutter package](https://pub.dev/packages/nosmai_effects_sdk)
- [React Native package](https://www.npmjs.com/package/@nosmai/react-native-effects-sdk)
- [Web package](https://www.npmjs.com/package/@nosmai/web-sdk)
