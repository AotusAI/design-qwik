---
name: Qwik City design rules
description: Qwik City design edit rules. Use when editing Qwik City source from Design Mode or for design changes in that stack.
trigger: manual
---
# Qwik City: Design Mode edit rules

Qwik. Click to source reads the dev inspector attribute (data-qwik-inspector, on in dev).
Components are component$(() => ...); keep the $ suffixes, useSignal and useTask$ intact. Use class=, not className.
Qwik City routes are src/routes/<path>/index.tsx; layouts are layout.tsx.
