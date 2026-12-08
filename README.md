# Tone Vault

A version-controlled archive of guitar tones saved as commented YAML files capturing guitar controls, pedalboard settings (in signal-chain order), and amp settings.

## Repository Structure

```text
tone-vault/
├── presets/                  # Saved tone presets (.yaml)
│   └── velvet-11.yaml
├── templates/                # Starter template for new presets
│   └── preset.template.yaml
└── README.md
```

## Presets

| Preset | Date | Amp | Tags | Notes |
| --- | --- | --- | --- | --- |
| [Velvet #11](presets/velvet-11.yaml) | 2026-12-08 | Vox AC10C1 | `chorus`, `lydian`, `sharp-11`, `muffled`, `edge-of-breakup`, `reverb` | Chorusy, slightly dirty, and muffled with lush 70s reverb. Dialed in for #11 chords. |

## Conventions

- **File naming**: Lowercase kebab-case in `presets/` (e.g., `presets/velvet-11.yaml`). Avoid `#` or spaces in filenames.
- **Knob positions**:
  - **Pedals & Amp**: Clock-face strings from `"7:00"` (min) to `"5:00"` (max), e.g., `"12:00"`, `"2:30"`.
  - **Guitar**: Numeric `0`–`10` scale (decimals like `8.5` are fine).
- **Signal chain**: Entries under `pedalboard` are ordered from guitar to amp.
- **YAML quoting**: Always quote clock-face values (`"1:30"`) and words like `"on"` / `"off"` so YAML 1.1 parsers do not coerce them into numbers or booleans.
- **Comments**: Use inline `#` comments to capture intent, feel, or why a control is dialed a certain way.

## Adding a New Preset

1. Copy `templates/preset.template.yaml` into `presets/<preset-name>.yaml`.
2. Fill in the metadata, guitar, pedalboard, amp settings, and comments.
3. Add a row to the **Presets** table above and commit.
