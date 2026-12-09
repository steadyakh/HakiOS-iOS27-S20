# HakiOS iOS 27.2 on the Galaxy S20 5G

Experimental port for the **Samsung Galaxy S20 5G (SM-G981B, x1s, Exynos 990, Mali-G77)**. A local test build boots to the Home Screen with touch and GPU rendering. **Smoothness is the main blocker**: Home Screen swipes stutter, app transitions are delayed, and Settings scrolling is uneven. Steady 60 FPS is the goal, not a result.

## Phone status

| Area | Status on this iOS 27.2 test phone |
| --- | --- |
| Boot, Home Screen and Settings | **Working in local tests.** Boots to the Home Screen and opens Settings; app launches and transitions can feel slow. |
| Touch and display | **Working in local tests.** Touch is usable in iOS. The init-only fix restored the normal 2× layout: **375×812 points** at **750×1624 render pixels**, with the **60 Hz** test baseline unchanged. |
| Graphics and frame delivery | **Working, but stutters.** Test 354 measured **20.28 s** for a cold compiled-shader miss and **283 ms** for the same key later in that boot. Test 359 presented only **four frames in a 12.6 s** scripted Settings window. A warm hit after reboot and steady scrolling are not verified. |
| Wi-Fi | **Not working end-to-end / not verified.** The available [BCM4375 link probe](https://github.com/steadyakh/HakiOS-Galaxy-S20/pull/5) and [local firmware staging](https://github.com/steadyakh/HakiOS-Galaxy-S20/pull/12) are development steps, not working Wi-Fi. |
| Audio | **Not verified on this build.** [Speaker bring-up code](https://github.com/steadyakh/HakiOS-Galaxy-S20/pull/13) is experimental; speaker output and microphone support are not confirmed. |
| Cellular | **Not supported by this port effort.** The LTE model is a different target. |
| Bluetooth, cameras and other hardware | **Not verified here.** Do not assume support from another model or iOS version. |
| Recovery | **Existing TWRP works independently.** The [new HakiOS boot-menu experiment](https://github.com/steadyakh/HakiOS-Galaxy-S20/pull/14) builds, but its touch, logs and boot paths are not verified on the phone. It does not replace TWRP. |

## Start here

- Browse the [Metal/Panfrost source](metal-e1/), [review diffs](patch-sets/), or [packaging script](tools/package-metal.py) here. You can also [download the starter ZIP](HakiOS-iOS27-source-starter.zip).
- [Read the measured stalls and local build context](metal-e1/S20-SMOOTHNESS-HANDOFF.md).
- [Follow the on-device test runbook](https://github.com/steadyakh/HakiOS-Galaxy-S20/blob/codex/dot-s20-test-runbook/metal-e1/SMOOTHNESS-CODEX-RUNBOOK.md).

## Where help is most useful

1. **Shader stall:** review [persistent shader caching](https://github.com/steadyakh/HakiOS-Galaxy-S20/pull/3/files). Compare the first draw, cold cache, and the first draw after reboot with the same build. Check for the same cache key and confirm the cache hit; don't just compare shader names.
2. **Uneven frames:** review [frame tracing](https://github.com/steadyakh/HakiOS-Galaxy-S20/pull/4/files) and use the [frame-log scorer](https://github.com/steadyakh/HakiOS-Galaxy-S20/pull/8/files). Measure Home Screen swipes, app open/close and real Settings scrolling separately. Report presented FPS, p95 frame time, long pauses and late swaps.
3. **Wi-Fi and audio:** review the probes above against the **SM-G981B** hardware and report precisely what was verified. Keep unrelated changes in separate patches.

Open an [issue in this repo](https://github.com/steadyakh/HakiOS-iOS27-S20/issues) with the exact model, build/commit, steps to reproduce, cold or warm boot, and a short redacted log. For an existing patch, comment on its linked PR. Don't include device identifiers, backups, firmware or private logs.

## What is and isn't included

The source starter comes from public development commit `55af2fb9098c7ec38df4c870f7b387695561135d`. It includes the Metal/Panfrost work, test notes, packaging script and selected review diffs. It's enough to review and discuss patches, **not** a complete iOS build or a flashable image. The exact local test checkout, proprietary system files and known-good BOOT image are not distributed here. [CI artifacts](https://github.com/steadyakh/HakiOS-Galaxy-S20/actions/workflows/x1s-metal27.yml) are graphics components, not phone images. Keep the known-good BOOT and work on one experiment at a time.

Contributor documentation references: [Jesvi iOS](https://github.com/jesvi-eulah/Jesvi-iOS) (per-device feature status and source map), [Scion](https://github.com/Scion-Project/scion-kernel) (tested vs. untested device notes and linked components), and [UniXNU](https://github.com/UniXNU/UniXNU) (clear porting and build entry points). These are references, not evidence that their hardware support works on this build.
