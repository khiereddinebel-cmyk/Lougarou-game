# LOUGAROU — Technical Architecture

**Engine:** Unity 6 LTS (`6000.3.25f1`) | **Render Pipeline:** URP (`17.3.0`)
**Platforms:** Android & iOS Smartphones (Landscape, Mobile-First) + Windows PC (Cross-Platform Multiplayer) | **Language:** C#

---

## 1. Existing Project Baseline (Inspected)

- **Template:** `com.Unity-Technologies.com.unity.template.urp-blank` ([ProjectSettings.asset](file:///c:/LOUGAROU/ProjectSettings/ProjectSettings.asset)).
- **URP Tiers Present:** `Mobile_RPAsset.asset` (`Mobile` quality tier) and `PC_RPAsset.asset` (`PC` quality tier) in [QualitySettings.asset](file:///c:/LOUGAROU/ProjectSettings/QualitySettings.asset), Linear color space (`m_ActiveColorSpace: 1`).
- **Input:** `com.unity.inputsystem` (`1.20.0`), `activeInputHandler: 1` (New Input System), [InputSystem_Actions.inputactions](file:///c:/LOUGAROU/Assets/InputSystem_Actions.inputactions).
- **Scripting Backend:** IL2CPP configured for Android (`Android: 1`); IL2CPP targeted for Android, iOS, and Windows Release builds where supported.
- **Installed Packages:** `ugui` (`2.0.0`, includes TMP), `ai.navigation` (`2.0.14`), `ai.inference` (`2.6.1`), `timeline` (`1.8.13`), `inputsystem` (`1.20.0`), `test-framework` (`1.6.0`). Multiplayer, Vivox, UGS, and Localization are not yet installed.
- **Cloud / Services:** [UnityConnectSettings.asset](file:///c:/LOUGAROU/ProjectSettings/UnityConnectSettings.asset) has `m_Enabled: 0` (not yet linked to Unity Cloud).
- **Logs:** [AssetImportWorker0.log](file:///c:/LOUGAROU/Logs/AssetImportWorker0.log) reports `LogAssemblyErrors (0ms)` (zero C# compilation errors).

---

## 2. Visual Direction & Camera Presentation

- **In-World Stylized 3D Direction:** Combines the expressive, readable 3D social-game presentation of *WePlay Liar Game* with the colorful, atmospheric fantasy world feel of *The Legend of Zelda: Breath of the Wild* (treated strictly as visual references, not assets to copy).
- **Role Card Artwork (Separate Style):** Role cards **retain their ornate, realistic dark-fantasy collectible-card style**—do not mix stylized character proportions onto the collectible cards.
- **Third-Person 3D Camera Presentation:** Elevated third-person camera framing the seated table/courtyard with dynamic focus transitions for active speakers, Captain turns, voting, and night/dawn reveals.
- **Character Animations & Expressions:** Expressive facial states, idle loops, walking/entry, sitting, hand/body gestures, social reactions, and meeting/pointing animations on a unified humanoid rig.
- **Environments:** Three mobile-optimized URP maps (**Medieval Village**, **Castle**, **Dark Forest**) using `Mobile_RPAsset.asset` / `PC_RPAsset.asset`, SRP Batcher-friendly materials, LODs, and ASTC mobile texture compression.

---

## 3. Cross-Platform Multiplayer, Hosting & Algeria Matchmaking

### Core Stack
- **Netcode:** **Unity Netcode for GameObjects (`com.unity.netcode.gameobjects`, NGO)** for Android, iOS, and Windows cross-play (4–12 players). Disable transitive `com.unity.netcode` automatic bootstrap (`DisableAutomaticBootstrap`) to prevent port `7979` conflicts.
- **Session, Matchmaking & Connectivity:** **Unity Multiplayer Services (`com.unity.services.multiplayer`)**.

### Hosting Architecture (Vendor-Agnostic Dedicated Server + Relay Listen Server)
> **Critical Correction:** Unity deprecated direct Multiplay Game Server Hosting for new allocations effective April 1, 2026. Keep `Lougarou.Gameplay` 100% independent of any hosting provider.

| Mode | Hosting Model | Security, Stability & Migration |
|---|---|---|
| **Mode A: Online Matchmaking** (Random Players) | **Dedicated Server (`UNITY_SERVER`)** behind an abstract `IServerAllocationProvider` / containerized Linux binary | Required for cheat-free public play and mobile stability. External hosting vendor will be selected only after comparative research and approval. |
| **Mode B: Private Rooms** (4–12 Friends) | **Listen Server + Unity Relay** (early testing & friend playtests) | `$0` hosting for friend groups. Host RAM holds match state; if the host exits or a mobile OS kills the backgrounded host app, the server terminates and closes the room cleanly (reconnect grace applies to **non-host clients** in Mode B and to **all players** in Mode A). |

### Mode A: Algeria Online Matchmaking
- **Geographic Scope:** Default search covers **all Algeria**; players can optionally select their **Wilaya** (58 Wilayas) and toggle **Wilaya-specific matchmaking**.
- **Progressive Expansion:** Matchmaker starts with tighter Wilaya/language pools (when requested) and **automatically expands** to all Algeria if insufficient players are found within a configurable wait window.
- **Language Preferences:** Matchmaking preference tags for **Algerian Darija**, **Arabic**, **French**, and **English** (distinct from the 3 official UI locales: `fr`, `ar`, `en`).
- **QoS / Latency First:** Route players using **measured network latency / QoS** (ping probes to server regions) rather than assuming geographic Wilaya proximity guarantees low ping.
- **Privacy Guarantee:** Never expose a player's phone number or precise location/Wilaya to other players.

### Mode B: Private Rooms
- 4–12 players, room codes & invitations, 3D lobby with selectable avatars and ready status.
- Host configures map, role deck, player count, Village Meeting timers, Captain rules, and chooses **Host as Player** (normal secret role, zero visibility into others' roles) or **Host as Game Manager** (no role; authorized pace/moderation controls only; cannot inspect secret roles or override server results).
- Reconnection keyed by persistent `PlayerId` (for non-host clients; host exit closes a Listen Server room cleanly).

---

## 4. Village Meeting, Captain System & Match Rules

- **Single Captain Office:** Implemented as **one unified Captain office** (do not split Mayor and Captain into separate roles).
- **Activation Rule:** When **10 or more eligible (living) players** are alive, the server triggers a **Captain Election** before/at the first Village Meeting (with deterministic server-side **tie-breaking** planned in `MeetingTurnController`).
- **Captain Privileges (Server-Authoritative):**
  1. **Double Vote:** Captain's vote counts with weight `2` in server-authoritative village vote tallying.
  2. **Speaking-Order Privileges:** `MeetingTurnController` grants the Captain the **first** speaking turn and the **final** closing turn during Village Meetings, with configurable discussion/turn timers plus **skip-turn / early-end turn** handling for AFK or finished speakers.
- **Captain Succession:** When the Captain is eliminated (Day or Night), the server opens a short **Succession Prompt** allowing the outgoing Captain to designate a living successor (with deterministic server fallback if the Captain disconnects or times out).
- **Eliminated Players (Strict Spectator Mode):** Receive **public match events only**, never see living players' secret roles, and **cannot vote or influence the match**.
- **AI Game Master (MVP):** Deterministic C# `MatchStateMachine` + `ActionResolutionQueue` + localized `Narrator_Templates` (**no LLM or TTS in MVP**).

---

## 5. Auth, Account Recovery & Voice Chat

### Authentication & Privacy (`com.unity.services.authentication`)
- **Guest Onboarding:** Anonymous guest accounts with **username and avatar setup** (no mandatory phone verification).
- **Account Linking & Recovery:** Planned via `IPlatformAuthService` (e.g., Unity Player Accounts / platform auth) for cross-platform avatar persistence.
- **Phone OTP (Optional Only):** Remains optional; must be evaluated for **SMS cost and Algerian carrier delivery** before any adoption. **Never store or expose phone numbers unnecessarily.**

### Cross-Platform Voice & Text Chat (`com.unity.services.vivox` v16.4+)
- `VivoxService.Instance` across Android, iOS, and Windows with **Push-to-Talk** (Landscape touch Hold-to-Speak + PC key binding).
- **Strict Channel Isolation per Room (`roomId`):**
  1. `lougarou_{roomId}_table`: Living players (Lobby, Village Meeting turns, Day).
  2. `lougarou_{roomId}_wolves`: Werewolves only (Night).
  3. `lougarou_{roomId}_dead`: Eliminated spectators only (isolated from living players).
- During **Village Meeting** turn-based speaking, `MeetingTurnController` can optionally enforce active-speaker mic gating on `table` so Captain first/final turns are respected cleanly.

---

## 6. Scalable Avatar, Role & Localization Systems

- **Avatars & Persistence:** **10 original stylized 3D avatars** built on a **modular `AvatarRecipe` + unified humanoid rig** (ready for future Bitmoji/Snapchat-style face, skin, eyes, hair, clothing, colors, and accessories). During **Milestones 2–4**, `AvatarRecipe` and local settings persist **on-device** behind `IAvatarPersistenceService`; **`com.unity.services.cloudsave`** and **`com.unity.remote-config`** are scheduled for **Milestone 5** (alongside account linking/recovery).
- **Roles & Abilities:** Immutable `RoleDefinitionSO` + `AbilityDefinitionSO` + server `IAbilityHandler` pipeline; targeted `RpcTarget.Single` secret reveals.
- **UI & Localization (`fr`, `ar`, `en`):** **uGUI + TextMeshPro** in **Landscape** (`Screen.safeArea` + `CanvasScaler`), `com.unity.localization`, and **`RTLTMPro` evaluation** for Arabic contextual shaping before production UI.
- **Asset Loading:** **Addressables (`com.unity.addressables`)** included in architecture, installed/adopted only when map/card asset sizes justify it.

---

## 7. Zero-Budget Development & Free-Tier Boundaries

| Service | Official Free Tier | Prototyping vs. Production Reality |
|---|---|---|
| **Unity Authentication** | Free (standard anonymous, platform, custom sign-ins) | Covers prototyping and launch auth; optional SMS/OTP incurs external carrier cost. |
| **Unity Lobby** | Free\* (fair-use limits, e.g., up to 60M lobbies/org/month) | Sufficient for Private Room discovery in prototyping and early launch. |
| **Unity Matchmaker** | Free\* (fair-use limits, e.g., up to 300M tickets/org/month) | Ticket matching is free; **does not include game server compute**. |
| **Unity Relay** | **50 average monthly CCU** & **3 GiB/CCU up to 150 GiB/month** free | Great for `$0` friend playtests (Mode B); exceeds free cap as concurrent players grow (`$0.16/avg CCU` + bandwidth). |
| **Unity Vivox** | **5,000 PCU** (Voice & Text) and **5,000 MAU** (Safe Text) free | Generous for prototyping and early launch; paid blocks apply above 5,000 PCU. |
| **Dedicated Servers (Mode A)** | **No unlimited free tier** | Prototype locally or on small dev containers; production Mode A requires an approved external hosting budget. |

---

## 8. Unity Folder & Assembly Structure

```text
Assets/
  _Project/
    Art/ (Avatars/, Cards/, Environments/, UI/)
    Audio/
    Data/ (Avatars/, Roles/, Abilities/, Maps/)
    Localization/ (en, fr, ar StringTables & AssetTables)
    Prefabs/ (Networking/, Avatars/, UI/)
    Scenes/ (Bootstrap.unity, MainMenu.unity, Map_Village.unity, Map_Castle.unity, Map_DarkForest.unity)
    Scripts/
      Core/        # Lougarou.Core.asmdef
      Data/        # Lougarou.Data.asmdef
      Gameplay/    # Lougarou.Gameplay.asmdef (Captain, MeetingTurns, MatchStateMachine)
      Networking/  # Lougarou.Networking.asmdef (NGO, Relay, Algeria Matchmaker, Vivox)
      UI/          # Lougarou.UI.asmdef (Landscape uGUI+TMP, RTL, Camera/HUD)
      Editor/      # Lougarou.Editor.asmdef
    Settings/      # Existing Mobile & PC URP assets + InputSystem
  Tests/
    EditMode/      # Lougarou.Tests.EditMode.asmdef
    PlayMode/      # Lougarou.Tests.PlayMode.asmdef
```

### Assembly Dependency Flow
`Lougarou.Core` ← `Lougarou.Data` ← `Lougarou.Gameplay` ← `Lougarou.Networking` & `Lougarou.UI`
