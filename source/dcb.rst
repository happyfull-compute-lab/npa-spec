DCB and Context
===============

Spec Field (10 words / 40 bytes)::

   0x00 sz     parent   size in words
   0x04 id     system   domain id
   0x08 edel   parent   exception delegation 0|1
   0x0C exc    child    local exception entry
   0x10 irq    system   interrupt handle
   0x14 ipa    parent   address constraint table
   0x18 ptb    child    page-table base (0 = inherit)
   0x1C child  parent   current child DCB
   0x20 sec    system   security group handle
   0x24 rsv    —        reserved

Impdef from 0x28 (e.g. ``isa``).

**No ``entry`` field.** First PC is a software argument to the first
``descend`` (ISA calling convention), not Spec memory.

Context (GPR/PC/SP/flags) is **outside** DCB, ISA-defined.
No ``saved_*`` / ``irq_saved_*`` in Spec.
