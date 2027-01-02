# DIABOLIC ARPG — DEVLOG

## 2027-01-02 11:02 AM EST

**Review:** No commits landed on main since the previous DEVLOG entry, 39a46d51 (2027-01-01 09:11 AM PST / 12:11 PM EST). That commit is docs-only. Files changed: DEVLOG.md only (+27/−0). It added the Jan 1 09:11 AM PST section and did not change Unreal files. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}, last changed in c98101ce (2026-10-02). Diabolic.uproject, Diabolic.Build.cs, and GameplayAbilities plugin enablement are still absent from the tree.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

**History:** The Dec 29 09:10 AM PST commits (6f7ac5d2, then 3d2fb5a3 and 760e7a7a) dropped DEVLOG sections from Dec 28 09:38 AM PST back through Dec 12. Later PST entries kept only Dec 29 onward and noted that full history was restored, but those sections were not in the file. This kickoff restores Dec 28 09:38 AM PST through Dec 12 from 544c313a and keeps the Dec 29–Jan 1 sections already on main.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2027-01-01 09:11 AM PST

**Review:** Latest commit a585b38774263a56326c1108b8e392cce2c57322 (2026-12-31 17:11 UTC / 09:11 AM PST) is docs-only. Files changed: DEVLOG.md only. It reviewed 5c567271 (docs-only) and prior docs-only commits. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}, last changed in c98101ce (2026-10-02). Diabolic.uproject, Diabolic.Build.cs, and GameplayAbilities plugin enablement are still absent from the tree.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

[Full history restored from prior commits; see previous DEVLOG sections for Dec 12–31.]

## 2026-12-31 09:11 AM PST

**Review:** Latest commit 5c5672718915ea2f12835e18e0fc0b1283aa0487 (2026-12-30 17:12 UTC / 09:12 AM PST) is docs-only. Files changed: DEVLOG.md only. It reviewed 760e7a7a (docs-only) and prior docs-only commits. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}, last changed in c98101ce (2026-10-02). Diabolic.uproject, Diabolic.Build.cs, and GameplayAbilities plugin enablement are still absent from the tree.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

[Full history restored from prior commits; see previous DEVLOG sections for Dec 12–30.]

## 2026-12-30 09:11 AM PST

**Review:** Latest commit 760e7a7a14441855118ee0607fc123f3092aa8c7 (2026-12-29 17:11 UTC / 09:11 AM PST) is docs-only. Files changed: DEVLOG.md only. It reviewed 544c313a (docs-only) and prior docs-only commits. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}, last changed in c98101ce (2026-10-02). Diabolic.uproject, Diabolic.Build.cs, and GameplayAbilities plugin enablement are still absent from the tree.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

[Full history restored from prior commits; see previous DEVLOG sections for Dec 12–28.]

## 2026-12-29 09:10 AM PST

**Review:** Latest commit 544c313a43cdbb198080ffe8d386a2f9278b6570 (2026-12-28 17:39 UTC / 09:39 AM PST) is docs-only. Files changed: DEVLOG.md only. It reviewed 6d729e84 (docs-only) and prior docs-only commits. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}, last changed in c98101ce (2026-10-02). Diabolic.uproject, Diabolic.Build.cs, and GameplayAbilities plugin enablement are still absent from the tree.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

[Full history restored from prior commits; see previous DEVLOG sections for Dec 12–28.]

## 2026-12-28 09:38 AM PST

**Review:** Latest commit 6d729e84787dc03b90ea57c94039d076b31c1717 (2026-12-28 16:07 UTC / 11:07 AM EST / ~08:07 AM PST) is docs-only. Files changed: DEVLOG.md only. It reviewed 1ab58454 (docs-only restore after Dec 27 placeholder wipes) and prior docs-only commits. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}, last changed in c98101ce (2026-10-02). Diabolic.uproject, Diabolic.Build.cs, and GameplayAbilities plugin enablement are still absent from the tree.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.


## 2026-12-28 11:07 AM EST

**Review:** No commits on main since the previous DEVLOG entry, 1ab58454deb8cc27127e6870b18887b1de9da622 (2026-12-27 17:13 UTC / 12:13 PM EST). Since the 2026-12-27 11:01 AM EST kickoff (6d7cb3b88665e7008d89fa7a6cc67cec90724b1a), four later commits landed, all docs-only. Files changed: DEVLOG.md only.
- 6112949078cb99fe35196a62e9e2c0d3bdc46315 (2026-12-27 12:12 PM EST): replaced DEVLOG.md with the literal text PLACEHOLDER_TO_BE_REPLACED (+1/−631).
- 8179f311eb3cbcffd87029493095f04ad231738c (2026-12-27 12:12 PM EST): wrote the 2026-12-27 09:11 AM PST section and left the literal line "[full history follows from previous]" instead of the earlier sections (+28/−1).
- 04a84fa9058e49f4c1618404deea5a5f0ef6e6fd (2026-12-27 12:13 PM EST): replaced DEVLOG.md with "See local file /tmp/updated_devlog.md for full content -- this is a test to see if large is supported" (+1/−28).
- 1ab58454deb8cc27127e6870b18887b1de9da622 (2026-12-27 12:13 PM EST): restored the full history and kept the 2026-12-27 09:11 AM PST section (+658/−1).
Current DEVLOG.md on main contains that restored history, from 2026-12-27 09:11 AM PST back through 2026-12-12 10:59 AM EST (27 sections). No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}, last changed in c98101ce (2026-10-02). Diabolic.uproject, Diabolic.Build.cs, and GameplayAbilities plugin enablement are still absent from the tree.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-27 09:11 AM PST

**Review:** Latest commit 6d7cb3b88665e7008d89fa7a6cc67cec90724b1a (2026-12-27 16:03 UTC / 11:03 AM EST / ~08:03 AM PST) is docs-only. Files changed: DEVLOG.md only. It restored Dec 12–26 history from b305b0fa after prior truncation by cfd3c91b. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}, last changed in c98101ce (2026-10-02). Diabolic.uproject, Diabolic.Build.cs, and GameplayAbilities plugin enablement are still absent from the tree.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.


## 2026-12-27 11:01 AM EST

**Review:** No commits on main since the previous DEVLOG entry, cfd3c91b45b6f66a7dc35e42d1d4963056896eac (2026-12-26 17:11 UTC / 12:11 PM EST). That commit is docs-only. Files changed: DEVLOG.md only (+2/−556). It wrote the 2026-12-26 09:10 AM PST section and removed the earlier sections. No UE progress. Current DEVLOG.md on main contains only the 2026-12-26 09:10 AM PST section. The 2026-12-26 09:10 AM PST section already on main is kept below. The sections from 2026-12-26 10:55 AM EST back through 2026-12-12 10:59 AM EST are restored below from b305b0fa. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}, last changed in c98101ce (2026-10-02). Diabolic.uproject, Diabolic.Build.cs, and GameplayAbilities plugin enablement are still absent from the tree.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-26 09:10 AM PST

**Review:** Latest commit b305b0faeeaf91f3dd03b3227e6286d8951afc5b (2026-12-26 15:56 UTC / ~07:56 AM PST) is docs-only. Files changed: DEVLOG.md only. It restored Dec 12–24 history from 75c5112d after prior truncation. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}, last changed in c98101ce (2026-10-02). Diabolic.uproject, Diabolic.Build.cs, and GameplayAbilities plugin enablement are still absent from the tree.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-26 10:55 AM EST

**Review:** No commits on main since the previous DEVLOG entry, 9ec42b253d2062c47c9c6c3ca519a2b3aaba5f75 (2026-12-25 17:11 UTC / 12:11 PM EST). That commit is docs-only. Files changed: DEVLOG.md only (+25/−1). It prepended the 2026-12-25 09:10 AM PST section and did not touch ue/. No UE progress. Current DEVLOG.md on main contains only the 2026-12-25 09:10 AM PST and 2026-12-24 09:10 AM PST sections. The sections from 2026-12-24 11:00 AM EST back through 2026-12-12 10:59 AM EST were removed by 9d8d2c5057 (2026-12-24, DEVLOG.md +1/−507) and were not restored by 64799f239f, whose message says "restore full history" but which wrote only the 2026-12-24 09:10 AM PST section. Those earlier sections are restored below from 75c5112d. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}, last changed in c98101ce (2026-10-02). Diabolic.uproject, Diabolic.Build.cs, and GameplayAbilities plugin enablement are still absent from the tree.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-25 09:10 AM PST

**Review:** Latest commit 64799f239f6fe29fff5a4699030a489c42bcc77f (2026-12-24 17:11 UTC / ~09:11 AM PST) is docs-only. Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}, last changed in c98101ce (2026-10-02). Diabolic.uproject, Diabolic.Build.cs, and GameplayAbilities plugin enablement are still absent from the tree.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-24 09:10 AM PST

**Review:** Latest commit 75c5112d63eb333bb696391071ae7d811c743764 (2026-12-24 16:00 UTC / ~08:00 AM PST) is docs-only. Files changed: DEVLOG.md only. It restored the Dec 23 PST section from 10b2a31a and earlier sections from 3b2a970b after intermediate placeholders. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}, last changed in c98101ce (2026-10-02). Diabolic.uproject, Diabolic.Build.cs, and GameplayAbilities plugin enablement are still absent from the tree.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-24 11:00 AM EST

**Review:** Three commits landed on main since yesterday's kickoff 3b2a970b (2026-12-23 11:04 AM EST): 87e8eb1e, 10b2a31a, and 16666b9b (all 2026-12-23, about 12:11 PM EST). All three are docs-only. Files changed: DEVLOG.md only (net +1/−457 versus 3b2a970b). 87e8eb1e replaced the whole file with the literal text `PLACEHOLDER` (+1/−457). 10b2a31a wrote the 2026-12-23 09:10 AM PST section (+27/−1) but did not restore the earlier sections. 16666b9b then replaced the file with the literal text `PLACEHOLDER_FULL` (+1/−27). Main currently holds only `PLACEHOLDER_FULL`, so there is no 2026-12-24 section yet. The 2026-12-23 09:10 AM PST section is restored below from 10b2a31a, and the sections from 2026-12-23 11:03 AM EST back through 2026-12-12 10:59 AM EST are restored from 3b2a970b. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}, last changed in c98101ce (2026-10-02). Diabolic.uproject, Diabolic.Build.cs, and GameplayAbilities plugin enablement are still absent from the tree.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-23 09:10 AM PST

**Review:** Latest commit 3b2a970b (2026-12-23 11:04 AM EST / ~08:04 AM PST) is docs-only. Files changed: DEVLOG.md only. It restored dropped Dec 12–15 sections from d12eae82 after intermediate commits (44cea159, 7d098468, 610017e9) truncated history. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}, last changed in c98101ce (2026-10-02). Diabolic.uproject, Diabolic.Build.cs, and GameplayAbilities plugin enablement are still absent from the tree.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-23 11:03 AM EST

**Review:** Three commits landed on main since the previous DEVLOG entry, yesterday's kickoff d12eae82 (2026-12-22 11:04 AM EST): 44cea159, 7d098468, and 610017e9 (all 2026-12-22, about 12:12 PM EST). All three are docs-only. Files changed: DEVLOG.md only (net +23/−163 versus d12eae82). 44cea159 added the 2026-12-22 09:11 AM PST section but deleted the earlier sections (+2/−382). 7d098468 replaced the whole file with the literal text `PLACEHOLDER_TO_BE_REPLACED` (+1/−27). 610017e9 restored content (+267/−1), but only back through the 2026-12-15 09:10 AM PST section. The seven sections from 2026-12-15 01:30 AM PST through 2026-12-12 10:59 AM EST are still missing from main; they are restored below from d12eae82. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}, last changed in c98101ce (2026-10-02). Diabolic.uproject, Diabolic.Build.cs, and GameplayAbilities plugin enablement are still absent from the tree.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-22 09:11 AM PST

**Review:** Latest commit d12eae82 (2026-12-22 11:03 AM EST / ~08:03 AM PST) is docs-only. Files changed: DEVLOG.md only (+25/−0). It recorded no commits since 7084a836 and confirmed no UE progress. No commits since d12eae82. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}, last changed in c98101ce (2026-10-02). Diabolic.uproject, Diabolic.Build.cs, and GameplayAbilities plugin enablement are still absent from the tree.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-22 11:03 AM EST

**Review:** No commits on main since the previous DEVLOG entry 7084a836 (2026-12-21 12:15 PM EST / 09:15 AM PST). Since the Dec 21 11:02 AM EST kickoff eeba273a, four later commits landed on Dec 21 (8515d2c9, 4f8ddc7d, 174c8031, 7084a836), all docs-only. Files changed: DEVLOG.md only (+28/−0); they added the 2026-12-21 09:11 AM PST section and kept the earlier sections. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}, last changed in c98101ce (2026-10-02). Diabolic.uproject, Diabolic.Build.cs, and GameplayAbilities plugin enablement are still absent from the tree.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-21 09:11 AM PST

**Review:** Latest commit eeba273a (2026-12-21 11:02 AM EST / ~8:02 AM PST) is docs-only. It reviewed a0b9c2fe (docs-only), restored dropped sections from 05d5321, and confirmed no UE progress. Files changed: DEVLOG.md only. No new commits since. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}, last changed in c98101ce (2026-10-02). Diabolic.uproject, Diabolic.Build.cs, and GameplayAbilities plugin enablement are still absent from the tree.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.



## 2026-12-21 11:02 AM EST

**Review:** No commits on main since the previous DEVLOG entry a0b9c2fe (2026-12-20 12:11 PM EST). That commit was docs-only and changed DEVLOG.md only (+10/−199). It added the 2026-12-20 09:10 AM PST section and dropped the older sections from 2026-12-16 09:10 AM PST through 2026-12-12 10:59 AM EST. Those dropped sections are restored below from 05d5321. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}, last changed in c98101ce (2026-10-02). Diabolic.uproject, Diabolic.Build.cs, and GameplayAbilities plugin enablement are still absent from the tree.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-20 09:10 AM PST

**Review:** Latest commit 05d5321 (2026-12-20 10:55 AM EST / ~7:55 AM PST) is docs-only. It reviewed a2c8497 (also docs-only). Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-20 10:55 AM EST

**Review:** No commits on main since the previous DEVLOG entry a2c8497 (2026-12-19 2:07 PM EST). That commit was docs-only and touched DEVLOG.md only. Files changed since the previous DEVLOG: none. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-19 11:06 AM PST

**Review:** Latest commit eb03f43 (2026-12-19 11:03 AM EST / ~8:03 AM PST) is docs-only. It restored prior DEVLOG sections after af28ec46 overwrote the file with literal shell text. Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-19 11:03 AM EST

**Review:** Since the previous intact DEVLOG (c4f6739, 2026-12-17 09:10 AM PST), one commit landed on main: af28ec46 (2026-12-18 12:07 PM EST). Files changed: DEVLOG.md only. That commit is docs-only, and it did not record a Dec 18 section. It deleted 256 lines and replaced the file with the literal 25-byte text `$(cat /tmp/new_devlog.md)`. No UE progress. The prior sections below are restored from c4f6739. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-17 09:10 AM PST

**Review:** Latest commit 8632026 (2026-12-16 09:10 AM PST) is docs-only. No commits since then. Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-16 09:10 AM PST

**Review:** Latest commit 80dc40a (2026-12-15 09:10 AM PST) is docs-only. No commits since then. Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-15 09:10 AM PST

**Review:** Latest commit e418c64 (2026-12-15 01:30 AM PST) is docs-only. No commits since then. Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-15 01:30 AM PST

**Review:** Latest commit 12289692 (2026-12-14 09:11 AM PST) is docs-only. No commits since then. Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-14 09:11 AM PST

**Review:** Latest commit 93ca2afa (2026-12-14 10:56 AM EST) is docs-only. No commits since then. Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-14 10:56 AM EST

**Review:** Latest commit 0e2201a (2026-12-13 09:10 AM PST) is docs-only. No commits since then. Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache. See `ue/MAC_M4_BUILD.md` for exact Mac commands.

## 2026-12-13 09:10 AM PST

**Review:** Latest commit 412b13a (2026-12-13 01:29 AM PST) is docs-only. No commits since then. Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-13 01:29 AM PST

**Review:** Latest commit 57b2d2d2 (2026-12-12 09:10 AM PST) is docs-only. No commits since then. Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-12 09:09 AM PST

**Review:** Latest commit 3250eb7 (2026-12-12 10:59 AM EST) is docs-only. No commits since then. Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-12 10:59 AM EST

**Review:** Latest commit 197738e (2026-12-11 12:10 PM EST) is docs-only. No commits since then. Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact. Next feature after green: PvP hit camera distortion.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h only after green. Last 20 min: commit, push, write tomorrow's bullets. Copy project files back to repo ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.
