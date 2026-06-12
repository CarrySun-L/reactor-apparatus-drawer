---
name: reactor-apparatus-drawer
description: Create and review editable scientific reactor apparatus diagrams for experimental workflows, especially gas-liquid-solid reactors, high-pressure autoclaves, slurry carbonation systems, mineralization setups, gas supply trains, sampling lines, tail-gas treatment, sensors, temperature control, and stirred reactors. Use when Codex needs to turn an experiment description, hand sketch, lab photo, methods text, thesis plan, or paper figure requirement into a figure brief, editable schematic, exported PNG/SVG/PPTX, or apparatus logic review.
---

# Reactor Apparatus Drawer

Use this skill to design scientific apparatus schematics where connection logic matters more than decoration. Always preserve the user's experimental logic and make the figure editable whenever possible.

## Core Workflow

1. Identify the experiment type, figure purpose, audience, and required output format.
2. Ask for missing critical information only when the apparatus logic cannot be inferred safely.
3. Write a figure brief before drawing. Use `templates/apparatus-figure-brief-template.md` when a full brief is needed.
4. Map every physical path separately: gas, liquid, slurry, solid addition, sampling, exhaust, pressure sensing, temperature sensing, heating or cooling, and control signals.
5. Draw the editable source first when practical, then export presentation or manuscript images.
6. Generate a self-check report after output. Use `references/apparatus-logic-checklist.md` for review.

## Input Requirements

Collect or infer the following:

- Figure title and use case, such as thesis proposal, manuscript methods, patent sketch, lab report, or presentation.
- Reactor type, such as high-pressure autoclave, stirred tank, tubular reactor, fixed bed, carbonation reactor, or circulation reactor.
- Material phases and flow paths, including gas, liquid, slurry, solid, product, and tail gas.
- Equipment list, including gas source, pressure regulator, valves, flow meter, pump, reactor, stirrer, heater, condenser, separator, back-pressure valve, sampling bottle, filter, centrifuge, sensors, and safety units.
- Port assignments on the reactor lid or body.
- Real connection order and flow direction.
- Key operating conditions that should appear in the figure, such as pressure, temperature, flow rate, stirring speed, liquid-solid ratio, reaction time, and sampling points.
- Required output formats and size constraints.

## Output Requirements

Create outputs in this order unless the user asks for only one step:

- `图稿说明.md` or `figure-brief.md`: A text-only apparatus brief listing components, connections, flow paths, labels, and forbidden drawing choices.
- Editable source: Prefer PPTX, SVG, or another editable format suitable for the user's workflow.
- Exported image: PNG for quick review, and SVG/PDF/TIFF when needed for manuscripts.
- `自检报告.md` or `self-check.md`: A concise review of apparatus logic, text, layout, and file completeness.

When the user asks to redo or revise an existing figure, overwrite the existing deliverable by default unless they explicitly ask for multiple versions.

## Drawing Rules

- Keep the reactor central and route utilities around it.
- Separate gas inlet, gas outlet, sampling, pressure sensing, and temperature sensing paths unless the experiment explicitly combines them.
- Use directional arrows on all process paths.
- Put valves, regulators, flow meters, pumps, and back-pressure valves in the real order of operation.
- Place labels near the relevant component or line, not far away in a disconnected legend.
- Use simple academic wording and avoid promotional phrases.
- Use color semantically and consistently, such as gas, liquid or slurry, sampling, heating or cooling, and monitoring.
- Ensure that any line entering a vessel has the correct insertion depth and function.
- Draw sensors according to their physical role: pressure sensors usually connect to a pressure port; temperature probes may extend into the medium; flow meters stay in the external line.

## High-Risk Logic Checks

Read `references/apparatus-logic-checklist.md` when the figure includes pressure vessels, gas-liquid-solid reactions, sampling lines, tail-gas handling, or safety devices.

Pay special attention to:

- Gas inlet depth and location.
- Gas outlet location and whether it should extend inside the reactor.
- Sampling line independence and insertion depth.
- Pressure sensor connection without false internal immersion.
- Temperature probe length and location.
- Stirrer shaft and impeller alignment.
- Heating bath or jacket coverage.
- Tail-gas separator, back-pressure valve, scrubber, absorber, or vent order.
- Safety devices such as relief valve, rupture disc, or check valve when the user provides them.

## Forbidden Actions

- Do not invent apparatus connections that contradict the user's provided experiment.
- Do not merge sampling and exhaust paths unless explicitly specified.
- Do not draw a pressure sensor as a long internal probe unless the user confirms that hardware.
- Do not omit components that determine safety, flow direction, or interpretability.
- Do not use decorative icons that obscure pipe logic or component order.
- Do not claim a figure is complete without checking the connection logic.
- Do not generate redundant filenames such as final, revised, new, or v2 unless the user asks.

## Self-Check Checklist

- [ ] A text figure brief was produced before drawing.
- [ ] All gas, liquid, slurry, sampling, exhaust, sensing, and control paths are separated or intentionally combined.
- [ ] Arrow directions match the experimental process.
- [ ] Reactor ports and insertion depths are physically plausible.
- [ ] Sensors are drawn according to their function.
- [ ] Valves and flow-control devices appear in the correct order.
- [ ] Labels are short, academic, and readable.
- [ ] Editable source and exported image are both preserved when requested.
- [ ] A self-check report was generated after output.

