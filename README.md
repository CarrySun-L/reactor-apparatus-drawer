# Reactor Apparatus Drawer

`reactor-apparatus-drawer` is a Codex Skill for creating and reviewing editable scientific reactor apparatus schematics.

It is intended for experimental workflows where connection logic matters, including:

- high-pressure autoclaves
- gas-liquid-solid reactors
- slurry carbonation and mineralization setups
- gas supply trains
- sampling lines
- tail-gas treatment
- pressure and temperature sensors
- stirred reactors
- heating baths and jackets

## What It Helps Produce

- Apparatus figure briefs before drawing
- Editable reactor schematics
- PNG, SVG, PPTX, PDF, or TIFF exports when requested
- Self-check reports focused on apparatus logic

## Included Files

```text
reactor-apparatus-drawer/
  SKILL.md
  agents/openai.yaml
  references/apparatus-logic-checklist.md
  templates/apparatus-figure-brief-template.md
```

## Typical Prompt

```text
Use $reactor-apparatus-drawer to draft an apparatus figure brief, then draw a reactor schematic with correct gas, sampling, sensor, and tail-gas paths.
```

## Design Principles

- Draw the figure brief before the figure.
- Preserve the user's real experiment logic.
- Keep gas inlet, gas outlet, sampling, pressure sensing, and temperature sensing paths distinct unless the experiment explicitly combines them.
- Prefer editable output first, then export review images.
- Generate a self-check report after output.

## License

MIT

