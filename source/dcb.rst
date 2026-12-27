DCB and Context
===============

The **DCB is the control word of one domain**, created by its **parent**.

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

**No ``entry`` field.** First PC is the parent-built Context
(software argument / ISA PCS), not Spec memory.

Access
------

* **Parent** creates the DCB and sets parent/system fields.
* **Child** may change **its own** fields (``exc``, ``ptb``, …) only
  through **dedicated DCB instructions** (``dcb.get`` / ``dcb.set`` or
  equivalent). Ordinary loads/stores are **not** required to police
  DCB field ownership.
* Parent/system fields are not writable by the child.

Context (GPR/PC/SP/flags) is **outside** DCB, ISA-defined.
No ``saved_*`` / ``irq_saved_*`` in Spec. Return values and ``reason``/
``x`` live in the ISA calling convention (ABI), not in the DCB.
