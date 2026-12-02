# Parked: needs the owner (money, accounts or credentials)

One line each, with the exact step. The agent appends; the owner removes a line once it's done.

- **Google Play uploads (17-0, Hearth).** The developer account exists, but "Create app" is greyed out
  until Play's account verification finishes (18-0/docs/android-release.md).
  - Once the app records exist: Play Console → Setup → API access → create a service account with "Release
    manager" on both apps.
  - Save its JSON key as `~/.config/lobby/play-service-account.json`.
  - Lobby then uploads phone, tablet, feature graphic and icon on its next run.
- **Amazon Appstore / Galaxy Store.** Both need a (free) developer account the owner creates. Assets are
  ready in `store/lobby/out/{amazon,galaxy}`.
- **Alexa.** No app has a skill yet. When one does, the skill's `skill.json` is discovered and the icons and
  card render automatically. Publishing needs an Amazon developer account.
- **Hinge Pop: rejected 0.3.2 still carries build 0.3.2 (2026-11-30; still so 2026-12-02).** The 0.5.2 frames are staged in
  `hinge-pop/store/lobby/out/appstore`, not uploaded, because they show villains and a Journey map that
  build doesn't have. Owner: App Store Connect → Hinge Pop → iOS App → either create version 0.5.2 (and
  attach build 202611192141.1), or in 0.3.2 → Build → swap to 202611192141.1. Lobby pushes on the next run.
  (Hold any resubmission until the 11-05 4.3/4.2.6 rejections are sorted together.)
