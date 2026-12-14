# Newbxpotato

Lightweight rebuild of **Newb X Legacy** (original source: https://github.com/devendrn/newb-x-mcbe) for Minecraft Bedrock 1.26.60+ (Android/Windows/iOS via a RenderDragon loader such as MB Loader, Wyvern or Hynis).

This rebuild starts from the original Newb source and adds:

- a soft grey night band across the night sky
- grey gradient night sky colours
- stronger ground reflection (`NL_GROUND_REFL 1.2`)
- a new ACES tonemap try with exposure/saturation tuned for brighter day lighting

## Build

Install Python 3.11+ and the requirements, run setup once, then pack:

```bash
pip install -r requirements.txt
./build.sh setup
./build.sh pack -p multiplatform
```

On Windows use `build.bat` instead of `build.sh`. The built `.mcpack` is written to `build/`.
