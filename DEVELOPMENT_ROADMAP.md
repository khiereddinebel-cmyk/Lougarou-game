# LOUGAROU — Milestone-Based Development Roadmap

Designed for a **solo developer** building **LOUGAROU** (Android, iOS, Windows PC; Landscape; Unity 6 LTS + URP) using a **zero-budget prototyping strategy** before any paid server commitment.

---

## Milestone 0: Foundation, Cloud Setup & Cross-Platform Skeleton
**Goal:** Link Unity Cloud, install Milestone 0 packages, and establish the hosting-agnostic project structure.
- Link project to Unity Cloud Dashboard ([UnityConnectSettings.asset](file:///c:/LOUGAROU/ProjectSettings/UnityConnectSettings.asset)) and enable **Authentication**, **Multiplayer Services (Sessions, Lobby, Matchmaker, Relay)**, and **Vivox**.
- Install Milestone 0 UPM packages: `com.unity.netcode.gameobjects`, `com.unity.services.multiplayer`, `com.unity.services.core`, `com.unity.services.authentication`, `com.unity.services.vivox`, `com.unity.localization`, `com.unity.multiplayer.playmode`. *(Defer `com.unity.addressables` until Milestone 4 asset-loading needs justify it.)*
- Disable `com.unity.netcode` automatic bootstrap if NGO 3.x is resolved.
- Create `Assets/_Project/` folders, `.asmdef` assemblies (`Core`, `Data`, `Gameplay`, `Networking`, `UI`, `Editor`, `Tests.*`), Landscape SafeArea UI root (`uGUI + TMP`), and `Bootstrap.unity` + `MainMenu.unity`.
- **Exit Criteria:** Zero compile errors; UGS initializes in `Bootstrap.unity`; MPPM launches 2+ local clients; Android, iOS, and Windows C# targets switch cleanly *(note: compiling Xcode/`.ipa` iOS builds requires macOS + Xcode)*.

---

## Milestone 1: Core Rules, Captain System, Modular Avatar Data & Arabic RTL
**Goal:** Prove deterministic C# game rules (including Captain & Meeting turns), modular avatar data, and 3-language Landscape UI.
- Implement `RoleDefinitionSO`, `AbilityDefinitionSO`, `MapDefinitionSO`, and **`AvatarRecipe` + `AvatarPresetSO`** (10 MVP slots + future Bitmoji-style modularity).
- Build deterministic server-side `MatchStateMachine`, `ActionResolutionQueue`, and **`MeetingTurnController`**:
  - **Single Captain office** triggered at **10+ living players** (election with deterministic **tie-breaking**, double vote, first & final speaking turns, configurable timers with **AFK/skip-turn** handling, and elimination succession).
  - Strict **Eliminated Spectator** enforcement (public events only; zero secret roles; no voting/influence).
  - Predefined localized `INarratorService` templates (no LLM/TTS).
- Write **EditMode unit tests** for 4–12 player rules, Captain election/double-vote/succession, Spectator isolation, and Host-as-Player vs. Host-as-Game-Manager permissions.
- Configure Unity Localization (`fr`, `ar`, `en`), **evaluate `RTLTMPro`**, and validate Arabic shaping on a Landscape uGUI+TMP Role Card prototype (ornate dark-fantasy card layout).
- **Exit Criteria:** All EditMode tests pass; Landscape prototype UI renders cleanly in French, Arabic (RTL), and English.

---

## Milestone 2: Private Rooms (Relay), Algeria Matchmaking & Greybox Table
**Goal:** Playable 4–12 player cross-platform matches in Mode B (Relay) and local `UNITY_SERVER` validation for Mode A.
- Implement `IPlatformAuthService` with **Anonymous Guest Accounts** (username + avatar setup, no mandatory phone) and local on-device `AvatarRecipe` persistence (behind `IAvatarPersistenceService` until Milestone 5 Cloud Save).
- Implement **Mode B (Private Rooms):** Room code/invite via Unity Relay, 3D avatar lobby + ready status, **Host as Player** and **Host as Game Manager** controls, non-host reconnect grace + clean host-disconnect room closure.
- Implement **Mode A (Algeria Online Matchmaking) & `UNITY_SERVER`:**
  - Matchmaking tickets supporting **All Algeria** default, optional **Wilaya** filter with auto-expansion, **Darija/Arabic/French/English** preferences, and **measured QoS latency** (strictly hiding phone/location).
  - Headless `UNITY_SERVER` target behind abstract `IServerAllocationProvider` (tested with a local dev allocator stub in M2).
- Build greybox Landscape 12-seat third-person table scene with 10 proxy avatars and `RpcTarget.Single` secret-role reveals.
- **Exit Criteria:** 4–12 cross-platform clients complete matches in Mode B (Relay) and local headless `UNITY_SERVER` (Mode A) with zero role leaks.

---

## Milestone 3: Cross-Platform Vivox Voice (Push-to-Talk) & Turn/Channel Isolation
**Goal:** Integrate Android/iOS/Windows Push-to-Talk voice & text chat with strict channel & Captain turn gating.
- Integrate `VivoxService.Instance` (v16+) with Android `Permission.Microphone` and iOS `NSMicrophoneUsageDescription` / interruption handling.
- Implement Landscape touch **Hold-to-Speak** Push-to-Talk + PC key PTT binding.
- Enforce isolated channels (`table`, `wolves`, `dead`) and wire Captain first/final speaking-turn audio cues/gating during Village Meetings.
- **Exit Criteria:** Android, iOS, and Windows players talk cross-platform via PTT; Werewolf night voice and Dead spectator voice are strictly isolated.

---

## Milestone 4: Stylized 3D World, 10 Expressive Avatars & Dark-Fantasy Role Cards
**Goal:** Deliver the dual visual direction—stylized 3D world/avatars + ornate dark-fantasy collectible role cards.
- Build/integrate **10 original stylized 3D avatars** (*WePlay Liar Game*-inspired expressiveness) on the unified rig (facial expressions, idle, walking, sitting, gestures, reactions, meeting animations).
- Build/integrate the 3 stylized URP maps (**Medieval Village**, **Castle**, **Dark Forest**; *BotW*-inspired colorful atmosphere) with third-person camera framing and `Mobile_RPAsset` / `PC_RPAsset` tuning.
- Integrate **ornate realistic dark-fantasy Role Card artwork** and reveal UI.
- Evaluate build size & memory; install and adopt **`com.unity.addressables`** if justified.
- **Exit Criteria:** All 3 maps and 10 avatars run smoothly within mobile frame/memory budgets.

---

## Milestone 5: External Hosting Evaluation, Account Linking & IL2CPP Release Prep
**Goal:** Approve external server hosting for Mode A, enable account recovery, and ship IL2CPP builds.
- Research and compare external Dedicated Server providers (and evaluate optional Phone OTP SMS cost/Algerian carrier delivery if desired) for your approval.
- Integrate approved `IServerAllocationProvider` for public Mode A Algeria matchmaking; install `com.unity.services.cloudsave` and `com.unity.remote-config` to migrate local `AvatarRecipe`/settings to Cloud Save + enable account linking/recovery.
- Profile and verify **IL2CPP** release builds on Android, iOS (via macOS + Xcode / CI runner), and Windows PC with 4–12 player cross-platform playtests.
- **Exit Criteria:** Stable target FPS on mobile & PC, verified Mode A Algeria matchmaking and Mode B private rooms.
