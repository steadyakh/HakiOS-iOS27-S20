# HakiOS iOS 27.2 source starter for Galaxy S20 5G (SM-G981B)

Source snapshot of the public iOS 27 development base at 55af2fb9098c7ec38df4c870f7b387695561135d. Includes the Metal/Panfrost sources, handoff, packaging script and selected review diffs. The diffs are independent; they are not merged or asserted to be buildable together. For the layout fix, use only the verified init-only variant, not the failed combined loader and init experiment.

- Project: https://github.com/steadyakh/HakiOS-Galaxy-S20
- Review and discuss the patches: https://github.com/steadyakh/HakiOS-Galaxy-S20/pulls
- Public CI Metal components: https://github.com/steadyakh/HakiOS-Galaxy-S20/actions/workflows/x1s-metal27.yml

This starter intentionally excludes old Git history, device firmware, proprietary system files, CI binaries, and phone images. It is not a full build checkout or a flashable package. It does not replace TWRP. Read the handoff before building or testing.
