# LOUGAROU — Technical Decisions & Risk Register

---

## 1. Decision Matrix

| ID | Area | Decision | Status |
|---|---|---|---|
| **TD-01** | Target Platforms & Orientation | **Android & iOS (Landscape, Mobile-First) + Windows PC**, cross-platform multiplayer | **Approved** |
| **TD-02** | Game Capacity & Modes | **4–12 players**; **Mode A (Online Matchmaking)** + **Mode B (Private Rooms)** | **Approved** |
| **TD-03** | Human Host Options (Mode B) | **Host as Player** (secret role, no access to others' roles) OR **Host as Game Manager** (no role, authorized controls only, no secret access/result override) | **Approved** |
| **TD-04** | Village Meeting & Captain | **Single Captain office** (activated at **10+ living players**): **double vote**, **first & final speaking turns**, configurable timers, **elimination succession**, server-authoritative | **Approved** |
| **TD-05** | Visual Direction | In-world stylized 3D social presentation (*WePlay Liar Game* + *Zelda: BotW* refs) with third-person camera & expressive animations; **Role cards keep ornate realistic dark-fantasy style** | **Approved** |
| **TD-06** | Eliminated Spectators | **Public events only**; never see living secret roles; cannot vote or influence match | **Approved** |
| **TD-07** | Netcode & Hosting | **NGO + Unity Multiplayer Services**. Mode B: **Listen Server + Relay** (early testing). Mode A: **Dedicated Server (`UNITY_SERVER`)** with **abstract provider** (no Unity Multiplay) | **Approved (Vendor Deferred)** |
| **TD-08** | Dedicated Server Vendor | Research & compare external providers before selecting; no paid vendor commitment without approval | **Deferred — Requires Future Approval** |
| **TD-09** | Algeria Matchmaking | **All Algeria default**, optional **Wilaya** + Wilaya-specific filter with auto-expansion, **Darija/Arabic/French/English** preferences, **measured QoS latency**, strict location/phone privacy | **Approved** |
| **TD-10** | Auth & Phone Policy | **Guest accounts** (username + avatar, no mandatory phone); planned account linking/recovery; **Phone OTP optional only** after SMS/Algerian carrier evaluation | **Approved** |
| **TD-11** | AI Game Master (MVP) | **Deterministic C# rules + predefined localized narration** (No LLM, no TTS) | **Approved** |
| **TD-12** | Avatar System & Persistence | **10 original stylized 3D avatars** on modular `AvatarRecipe` + unified rig (Bitmoji-style creator post-MVP); local on-device persistence in M2–M4, migrating to **Cloud Save + Remote Config** in M5 | **Approved** |
| **TD-13** | Voice & Text Chat | **Vivox v16+** with **Push-to-Talk** and isolated `table`, `wolves`, and `dead` channels | **Approved** |
| **TD-14** | UI, Localization & RTL | **uGUI + TMP** (Landscape); **French, Arabic, English**; evaluate **`RTLTMPro`** before production | **Approved** |
| **TD-15** | Addressables & Release Backend | **Addressables** adopted only when justified; **IL2CPP** for Android, iOS, and Windows releases | **Approved** |

---

## 2. Cost-Risk Table (Zero-Budget Prototyping vs. Production)

| Component | Free Prototyping Scope | Production Cost / Scaling Risk | Mitigation |
|---|---|---|---|
| **Authentication / Lobby / Matchmaker** | `$0` (UGS free / fair-use tiers) | Minimal risk within fair-use limits | Keep `IPlatformAuthService` & matchmaking tickets lightweight. |
| **Unity Relay (Mode B)** | `$0` up to **50 avg CCU** & **150 GiB/mo** | Exceeding 50 avg CCU without billing blocks UGS APIs (`$0.16/avg CCU` + bandwidth) | Use Relay for friend playtests & private rooms; monitor UGS quota alerts. |
| **Unity Vivox** | `$0` up to **5,000 PCU** (Voice/Text) & **5,000 MAU** (Safe Text) | Sharp jump in cost above 5,000 PCU | Monitor PCU; keep channels scoped per active room. |
| **Mode A Dedicated Servers** | Local `UNITY_SERVER` / dev testing (`$0`) | **No free unlimited hosting**; 24/7 public matchmaking servers require monthly compute + bandwidth | Keep `UNITY_SERVER` vendor-agnostic; research & approve external host before public Mode A launch. |
| **Optional Phone OTP** | `$0` (not used for guest accounts) | International SMS to Algerian carriers (Mobilis/Djezzy/Ooredoo) has per-SMS cost & delivery variance | Keep guest accounts phone-free; evaluate carrier delivery & cost before enabling optional OTP. |

---

## 3. Technical Risks & Mitigations

1. **Dedicated Server Hosting Cost & Vendor Selection (Post-Multiplay Deprecation):** Keep `Lougarou.Gameplay` independent of hosting SDKs; run comparative vendor evaluation before committing.
2. **Algerian ISP Routing vs. Wilaya Proximity:** Use measured QoS/ping rather than assuming same-Wilaya players have optimal routing; expand pools automatically.
3. **Captain Turn & Voice Desync:** Synchronize `MeetingTurnController` timers and Vivox mute/unmute states server-authoritatively so Captain first/final turns work smoothly on mobile and PC.
4. **Stylized 3D + 12 Avatars on Mobile GPU/RAM:** Enforce unified rig, SRP Batcher materials, LODs, ASTC textures, and `Mobile_RPAsset.asset`.
5. **Arabic (`ar`) & Darija RTL Rendering:** Validate `RTLTMPro` + Arabic fallback font in Milestone 1 before full UI production.
6. **NGO 3.x Transitive `com.unity.netcode` Port `7979` Conflict:** Disable automatic bootstrap (`DisableAutomaticBootstrap`) immediately upon installing NGO.
7. **iOS Build & Xcode Requirement (Windows Workstation):** Unity on Windows can switch to the iOS target and compile C# scripts, but cannot compile Xcode projects or produce signed `.ipa` builds without **macOS + Xcode** (local Mac or macOS CI runner) for M3/M5 iOS testing and release.
8. **Listen-Server Host Disconnects (Mode B):** A mobile host backgrounding the app terminates the Listen Server for all 4–12 players; reconnect grace applies to non-host clients only.
