DCB and ISA boundary
====================

The **DCB is the control word of one domain**, created by its **parent**.

NPA owns only:

* the **DCB object** (this section), and
* one architectural register: **``current_dcb``**.

Everything else — ``pc``, ``sp``, ``lr``/``ra``, GPRs, flags — is
**ISA state**. Software saves and restores those with the ISA calling
convention or the ISA’s own trap frames. NPA does **not** define a long
Context record. The only “where is execution” notion NPA keeps is
**which domain is current**: ``current_dcb``.

Spec Field (10 words / 40 bytes)::

   0x00 sz     parent   size in words
   0x04 id     system   domain id
   0x08 edel   parent   exception delegation 0|1
   0x0C exc    child    local exception / service entry
   0x10 irq    system   interrupt handle
   0x14 ipa    parent   address constraint table
   0x18 ptb    child    page-table base (0 = inherit)
   0x1C child  parent   current child DCB
   0x20 sec    system   security group handle
   0x24 rsv    —        reserved

Impdef from 0x28 (e.g. ``isa``).

Hardware field (not part of the software Spec layout; width = XLEN)::

   parent_dcb  hw   parent domain DCB address

**``parent_dcb``**

* **Not filled at create** by software (parent or child).
* **Written by hardware on ``descend``**:
  ``child.parent_dcb ← current_dcb`` (the caller’s DCB).
* **Read only by hardware on ``ascend``** (walk up one level).
* Child cannot load/store the DCB at all (see Access), so it cannot
  learn the parent pointer. Self-knowledge of a DCB **address as a
  token** is fine; unrestricted DCB memory access is not.

**No ``entry`` field.** First ``pc`` is an ISA/ABI argument to the
first ``descend``, not Spec memory.

Access
------

* **Parent** creates the DCB and sets parent/system fields.
* **Child** may change **its own** fields (``exc``, ``ptb``, …) only
  through **dedicated DCB instructions** (``dcb.get`` / ``dcb.set`` or
  equivalent). Ordinary loads/stores must not decode DCB field
  ownership. **``parent_dcb`` is never readable/writable by ``dcb.*``.**
* Parent/system fields are not writable by the child.

Return status, ``reason``/``x``, and ``entry`` live in the ISA
calling convention (ABI), not in the DCB.
