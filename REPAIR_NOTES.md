# Repair notes

Initial diagnosis: the action popover is rendering as a failed iframe rather than reaching the Stat Bubbles React UI.

Investigating manifest/build compatibility first. Current Owlbear Rodeo documentation specifies manifest_version 1; this fork previously had manifest_version 2.

Build/deployment trigger: 2026-08-18.

No application logic changes yet.
