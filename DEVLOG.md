# DIABOLIC ARPG — DEVLOG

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
