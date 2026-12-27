# DIABOLIC ARPG — DEVLOG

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

[full history follows from previous]