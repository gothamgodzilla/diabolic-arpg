# DIABOLIC ARPG — DEVLOG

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
