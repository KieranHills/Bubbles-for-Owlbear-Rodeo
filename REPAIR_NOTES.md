# Repair notes

Initial diagnosis: the action popover is rendering as a failed iframe rather than reaching the Stat Bubbles React UI.

Investigating manifest/build compatibility first. Current Owlbear Rodeo documentation specifies manifest_version 1; this fork currently has manifest_version 2.

No application logic changes yet.
