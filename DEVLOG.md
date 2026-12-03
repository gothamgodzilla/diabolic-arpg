# DIABOLIC ARPG — DEVLOG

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

## 2026-12-02 10:59 AM EST

**Review:** Latest commit 583fc61 (Dec 1) and 75aea3e are docs-only. Files changed: DEVLOG.md only. No UE progress; nothing new landed on main since.

**Blocker status:** Diabolic.uproject missing. Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing. GameplayAbilities plugin not enabled. ue/ holds only MAC_M4_BUILD.md and Source/Diabolic/Combat sources. Module does not compile.

### Today's objectives
1. **Deep work (one feature):** Diabolic.uproject + GAS modules/plugin enablement, green compile on M4 Max. Only shippable artifact.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h. Last 20 min: commit, push, write tomorrow's bullets. Copy back to ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache.

## 2026-12-01 09:13 AM PST / 12:13 PM EST

**Review of latest:** docs-only (prior Dec 1 10:59 AM EST entry and Nov 30 commits). Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}. Blocker unchanged: no Diabolic.uproject exists; no Diabolic.Build.cs with GameplayAbilities/GameplayTags/GameplayTasks; GameplayAbilities plugin not enabled; combat sources not linked; module does not compile.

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

## 2026-11-30 09:11 AM PST / 12:11 PM EST

**Review of latest (1e46cea, 2026-11-30 10:58 AM EST):** docs-only. Reviewed prior docs-only commit 90b29af. Files changed: DEVLOG.md only (+14 lines). No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}. Blocker unchanged: no Diabolic.uproject exists; no Diabolic.Build.cs with GameplayAbilities/GameplayTags/GameplayTasks; GameplayAbilities plugin not enabled; combat sources not linked; module does not compile.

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

## 2026-11-30 10:57 AM EST

**Review of latest (90b29af, 2026-11-29 12:14 PM EST):** docs-only. Since the previous entry only DEVLOG.md changed (commits d3c4dfc, 90b29af). No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing. Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing. GameplayAbilities plugin not enabled. Combat sources not linked; module does not compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++, no starter content) + enable GameplayAbilities + Build.cs with GameplayAbilities/GameplayTags/GameplayTasks, then GenerateProjectFiles + Build DiabolicEditor Mac Development until green.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h. Last 20 min: commit, push, update DEVLOG, write tomorrow's bullets. Copy project files back to ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache.

## 2026-11-29 09:13 AM PST

**Review of latest (d3c4dfc, 2026-11-29 ~07:55 AM PST / 10:55 AM EST):** docs-only. Reviewed prior docs-only commit 7d39d34. Files changed: DEVLOG.md only (+12 lines). No UE progress. ue/ contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}. Blocker unchanged: no Diabolic.uproject exists; no Diabolic.Build.cs with GameplayAbilities/GameplayTags/GameplayTasks; plugin not enabled; combat sources not linked; module does not compile.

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

## 2026-11-28 09:11 AM PST

**Review of latest (ae2ea9c, 2026-11-28 ~08:03 AM PST):** docs-only. Reviewed prior docs-only commit a46eda7. Files changed: DEVLOG.md only. No UE progress. ue/ contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}. Blocker unchanged: no Diabolic.uproject exists; no Diabolic.Build.cs with GameplayAbilities/GameplayTags/GameplayTasks; plugin not enabled; combat sources not linked; module does not compile.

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

## 2026-11-28 11:03 AM EST

**Review of latest (a46eda7, 2026-11-27):** DEVLOG-only commit; files changed: DEVLOG.md. Docs-only, no UE progress. ue/ still contains only MAC_M4_BUILD.md and Source/. Blocker status: Diabolic.uproject MISSING; Diabolic.Build.cs with GameplayAbilities/GameplayTags/GameplayTasks MISSING; plugin enablement MISSING; module does not compile.

### Today's objectives

1. **Deep work (one feature, 3-5h):** Create Diabolic.uproject (Blank C++ desktop, no starter) + enable GameplayAbilities + Build.cs modules (GameplayAbilities, GameplayTags, GameplayTasks) + GenerateProjectFiles + Build.sh DiabolicEditor Mac Development to green compile.

2. Polish (only if 1 is green, 2-4h block): pawn setup.

3. Polish (only if 1 is green): melee + scarab.

**Protocol:** No Discord or X during deep work. Last 20 min: commit, push, update DEVLOG, write tomorrow's bullets. Copy project back to ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache.

## 2026-11-27 09:15 AM PST

**Review of latest (b50fc48, 2026-11-26):** docs-only. Reviewed prior docs-only commit dd2b7f3. No UE progress. Blocker unchanged: no Diabolic.uproject exists; combat sources (AttributeSet, DamageExecution) are not linked; module does not compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content) + enable GameplayAbilities plugin + add modules to Build.cs + GenerateProjectFiles + Build.sh DiabolicEditor Mac Development so combat sources compile and link. Green compile is the only shippable artifact.

2. Polish (only if 1 is green): pawn setup.

3. Polish (only if 1 is green): melee + scarab.

**Rules:** No Discord. No X during deep work. Copy project files back to repo `ue/` excluding Binaries/ and Intermediate/ after green build.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-11-26 09:15 AM PST

**Review of latest (dd2b7f3, 2026-11-25):** docs-only. Reviewed prior docs-only commit 2293318. No UE progress. Blocker unchanged: no Diabolic.uproject exists; combat sources (AttributeSet, DamageExecution) are not linked; module does not compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content) + enable GameplayAbilities plugin + add modules to Build.cs + GenerateProjectFiles + Build.sh DiabolicEditor Mac Development so combat sources compile and link. Green compile is the only shippable artifact.

2. Polish (only if 1 is green): pawn setup.

3. Polish (only if 1 is green): melee + scarab.

**Rules:** No Discord. No X during deep work. Copy project files back to repo `ue/` excluding Binaries/ and Intermediate/ after green build.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-11-25 09:12 AM PST

**Review of latest (2293318, 2026-11-24):** docs-only. Reviewed prior docs-only commit cbb7c357. No UE progress. Blocker unchanged: no Diabolic.uproject exists; combat sources (AttributeSet, DamageExecution) are not linked; module does not compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content) + enable GameplayAbilities plugin + add modules to Build.cs + GenerateProjectFiles + Build.sh DiabolicEditor Mac Development so combat sources compile and link. Green compile is the only shippable artifact.

2. Polish (only if 1 is green): pawn setup.

3. Polish (only if 1 is green): melee + scarab.

**Rules:** No Discord. No X during deep work. Copy project files back to repo `ue/` excluding Binaries/ and Intermediate/ after green build.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-11-24 09:15 AM PST

**Review of latest (cbb7c357, 2026-11-23):** docs-only. Reviewed prior docs-only commit 6aa526bb. No UE progress. Blocker unchanged: no Diabolic.uproject exists; combat sources (AttributeSet, DamageExecution) are not linked; module does not compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject (Blank C++ desktop, no starter content) + enable GameplayAbilities plugin + add modules to Build.cs + GenerateProjectFiles + Build.sh DiabolicEditor Mac Development so combat sources compile and link. Green compile is the only shippable artifact.

2. Polish (only if 1 is green): pawn setup.

3. Polish (only if 1 is green): melee + scarab.

**Rules:** No Discord. No X during deep work. Copy project files back to repo `ue/` excluding Binaries/ and Intermediate/ after green build.

### Exact Mac commands if still blocked

Epic Launcher → UE 5.5 → Blank C++ Diabolic desktop no starter. Close editor. Copy combat sources from `ue/Source/Diabolic/Combat/`. Add modules to `Diabolic.Build.cs`. Enable GameplayAbilities plugin in `.uproject`. Then:

```bash
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$HOME/dev/Diabolic/Diabolic.uproject" -game
"/Users/Shared/Epic Games/UE_5.5/Engine/Build/BatchFiles/Mac/Build.sh" DiabolicEditor Mac Development -project="$HOME/dev/Diabolic/Diabolic.uproject"
```

See `ue/MAC_M4_BUILD.md` for full context.

## 2026-11-29 10:55 AM EST

**Review of latest (7d39d34, 2026-11-28 12:12 PM EST):** docs-only. Files changed: DEVLOG.md only (prior ae2ea9c also DEVLOG-only). No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/. Blocker unchanged: no Diabolic.uproject; no Diabolic.Build.cs with GameplayAbilities/GameplayTags/GameplayTasks; GameplayAbilities plugin not enabled; module does not compile.

### Today's objectives

1. **Deep work (one feature):** Create Diabolic.uproject + Diabolic.Build.cs (GameplayAbilities, GameplayTags, GameplayTasks) + enable GameplayAbilities plugin so existing combat sources compile green (UE 5.5, Mac Development).
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h. Last 20 min: commit, push, write tomorrow's bullets; copy back to ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache.

## 2026-12-01 10:59 AM EST

**Review of latest (8f149d8, 2026-11-30 12:14 PM EST):** docs-only. Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/ (Combat AttributeSet/DamageExecution). Blocker status: no Diabolic.uproject; no Diabolic.Build.cs with GameplayAbilities/GameplayTags/GameplayTasks; GameplayAbilities plugin not enabled; module does not compile.

### Today's objectives

1. **Deep work (one feature):** Diabolic.uproject + GAS green compile (Blank C++ UE 5.5, enable GameplayAbilities, add modules to Build.cs, GenerateProjectFiles + Build DiabolicEditor Mac Development). Green compile is the only shippable artifact.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab; next feature after green: PvP hit camera distortion.

**Protocol:** deep work 3-5h, no Discord or X; polish 2-4h; last 20 min: commit, push, write tomorrow's bullets; copy back to ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache.

## 2026-12-03 11:05 AM EST

**Review:** Latest commit 28d0f76 (2026-12-02) is docs-only; prior d28dd7c and 583fc61 also docs-only. Files changed: DEVLOG.md only. No UE progress. ue/ still contains only MAC_M4_BUILD.md + Source/Diabolic/Combat/{DiabolicAttributeSet,DiabolicDamageExecution}.{h,cpp}.

**Blocker status:** Diabolic.uproject missing. Diabolic.Build.cs (GameplayAbilities/GameplayTags/GameplayTasks) missing. GameplayAbilities plugin not enabled. Combat sources not linked; module does not compile.

### Today's objectives

1. **Deep work (one feature):** Diabolic.uproject + GAS green compile (Blank C++, enable GameplayAbilities, Build.cs modules, GenerateProjectFiles.sh + Build.sh DiabolicEditor Mac Development). Green compile is the only shippable artifact.
2. Polish (only if 1 is green): pawn setup.
3. Polish (only if 1 is green): melee + scarab, then PvP hit camera distortion.

**Protocol:** Deep work 3-5h, no Discord or X. Polish 2-4h. Last 20 min: commit, push, update DEVLOG, write tomorrow's bullets. Copy project files back to ue/ excluding Binaries/Intermediate/Saved/DerivedDataCache.
