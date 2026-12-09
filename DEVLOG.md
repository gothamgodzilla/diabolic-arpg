# DIABOLIC ARPG — DEVLOG

## 2026-12-09 10:56 AM EST

**Review:** No commits on main since the previous DEVLOG entry 881b1a0 (2026-12-08 09:10 AM PST / 12:11 PM EST). That commit is docs-only. Files changed: DEVLOG.md only (+25). No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}. Combat sources include AttributeSet.h / AbilitySystemComponent.h and GameplayEffectExecutionCalculation.h, so they still need the GAS modules to link.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact.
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

## 2026-12-08 09:10 AM PST

**Review:** Latest commit d103084 (2026-12-08 11:01 AM EST / 08:01 AM PST) is docs-only. Files changed: DEVLOG.md only (+25). No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}. Combat sources include AttributeSet.h / AbilitySystemComponent.h and GameplayEffectExecutionCalculation.h, so they still need the GAS modules to link.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact.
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

## 2026-12-08 11:01 AM EST

**Review:** No commits on main since the previous DEVLOG entry 9b4fe76 (2026-12-07 09:12 AM PST / 12:13 PM EST). That commit is docs-only. Files changed: DEVLOG.md only (+25). No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}. Combat sources include AttributeSet.h / AbilitySystemComponent.h and GameplayEffectExecutionCalculation.h, so they still need the GAS modules to link.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact.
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

## 2026-12-07 09:12 AM PST

**Review:** Latest commit 0bc9270 (2026-12-06 09:09 AM PST) is docs-only. Reviewed prior c5ef28e (also docs-only). Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact.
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

## 2026-12-06 09:09 AM PST

**Review:** Latest commit c5ef28e (2026-12-06 ~07:57 AM PST) is docs-only. Reviewed prior e019a1b (also docs-only). Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content, UE 5.5) + enable GameplayAbilities plugin + add GameplayAbilities/GameplayTags/GameplayTasks to Diabolic.Build.cs so combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact.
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

## 2026-12-06 10:57 AM EST

**Review:** Latest commit e019a1b (2026-12-05, devlog-only) follows 181aec2 (also devlog-only). Files changed: DEVLOG.md only. Docs-only; no UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++, UE 5.5) + enable GameplayAbilities plugin + Diabolic.Build.cs with GameplayAbilities/GameplayTags/GameplayTasks, so the combat sources compile and link (GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h. Last 20 min: commit, push, write tomorrow's bullets. Copy back to ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache.

## 2026-12-05 09:09 AM PST

**Review:** Latest commit 181aec2 (2026-12-05 ~08:01 AM PST) is docs-only. Reviewed prior 2ff5743 (also docs-only). Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content) + enable GameplayAbilities plugin + add modules to Build.cs + GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development so combat sources compile and link. Green compile is the only shippable artifact.

2. Polish (only if 1 is green): pawn setup.

3. Polish (only if 1 is green): melee + scarab.

**Rules:** No Discord. No X during deep work. Green compile is the only shippable artifact. Copy project files back to repo ue/ excluding Binaries/Intermediate.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-04 09:13 AM PST

**Review:** Latest commit d2a1d11 (2026-12-04 ~07:58 AM PST) is docs-only. Reviewed prior cee5eb1 (also docs-only). Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content) + enable GameplayAbilities plugin + add modules to Build.cs + GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development so combat sources compile and link. Green compile is the only shippable artifact.

2. Polish (only if 1 is green): pawn setup.

3. Polish (only if 1 is green): melee + scarab.

**Rules:** No Discord. No X during deep work. Green compile is the only shippable artifact. Copy project files back to repo ue/ excluding Binaries/Intermediate.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-04

**Review:** Latest commits cee5eb1 / ec7feaf / cddcd19 (2026-12-03 ~12:17 PM EST) are docs-only. Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; combat sources not linked; no compile.

### Today's objectives
1. **Deep work (3-5h, single feature):** create Diabolic.uproject (UE 5.5, GameplayAbilities plugin enabled) + Diabolic.Build.cs with GameplayAbilities/GameplayTags/GameplayTasks, link the combat sources, reach a green compile on M4 Max.
2. **Polish (gated on 1 green):** fix compile warnings and verify AttributeSet/DamageExecution replication notes.
3. **Polish (gated on 1 green):** PIE smoke test of damage execution; stub PvP hit camera-distortion hook for next feature.

**Protocol:** deep work 3-5h with no Discord or X; polish 2-4h; last 20 min: commit, push, write tomorrow's bullets; copy back to ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache.

## 2026-12-03 09:16 AM PST

**Review:** Latest commit 87a8f8e (2026-12-03 ~08:03 AM PST) is docs-only. Reviewed prior 28d0f76 (also docs-only). Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}. Blocker unchanged: no Diabolic.uproject exists; no Diabolic.Build.cs with GameplayAbilities/GameplayTags/GameplayTasks; GameplayAbilities plugin not enabled; combat sources not linked; module does not compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content) + enable GameplayAbilities plugin + add modules to Build.cs + GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development so combat sources compile and link. Green compile is the only shippable artifact.

2. Polish (only if 1 is green): pawn setup.

3. Polish (only if 1 is green): melee + scarab.

**Rules:** No Discord. No X during deep work. Green compile is the only shippable artifact. Copy project files back to repo ue/ excluding Binaries/Intermediate.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-12-02 09:16 AM PST / 12:16 PM EST

**Review:** Latest commit d28dd7c (2026-12-02) is docs-only. Reviewed prior 583fc61 (also docs-only). Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}. Blocker unchanged: no Diabolic.uproject exists; no Diabolic.Build.cs with GameplayAbilities/GameplayTags/GameplayTasks; GameplayAbilities plugin not enabled; combat sources not linked; module does not compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content) + enable GameplayAbilities plugin + add modules to Build.cs + GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development so combat sources compile and link. Green compile is the only shippable artifact.

2. Polish (only if 1 is green): pawn setup.

3. Polish (only if 1 is green): melee + scarab.

**Rules:** No Discord. No X during deep work. Green compile is the only shippable artifact. Copy project files back to repo ue/ excluding Binaries/Intermediate.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

(Full prior DEVLOG history preserved in git; see commits before 2026-12-03 for complete entries.)

## 2026-12-05 11:00 AM EST

**Review:** Only new commit since the last entry is 2ff5743 (2026-12-04, DEVLOG.md only). Docs-only; no UE progress. Files changed: DEVLOG.md. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing; Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing; GameplayAbilities plugin not enabled; no compile.

### Today's objectives

1. **Deep work (one feature):** Diabolic.uproject + GAS green compile (Blank C++ project, enable GameplayAbilities, add GameplayAbilities/GameplayTags/GameplayTasks to Build.cs, link combat sources, build DiabolicEditor Mac Development).
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab; next feature after green is PvP hit camera distortion.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h. Last 20 min: commit, push, write tomorrow's bullets; copy project back to ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache.
