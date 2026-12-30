DCB, Context, and ISA boundary
==============================

A **domain object** in memory has two parts:

* **DCB** — the control word of **one domain** (parent-created).
* **CONTEXT** — the execution snapshot of **that domain** (pc, status, …).

**One pair per domain.** On a hart, NPA runs **one domain at a time**
(``current_dcb``); peer domains never execute concurrently on the same
hart. Multi-thread inside a domain is **software scheduling**: the
scheduler copies CONTEXT in and out (the same way an OS saves ``epc``).

NPA owns **DCB + CONTEXT + ``current_dcb``**. Compiler-visible registers
(GPR/FP) stay ISA.

DCB Spec Field (10 words / 40 bytes)::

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

Hardware field (XLEN, not software Spec layout)::

   parent_dcb  hw   parent DCB address (filled on enter)

CONTEXT (per domain; width platform-defined)::

   pc       execution / resume / first ``entry``
   status   privilege / mask bits (not compiler flags)

**``entry`` and CONTEXT**

* **create**: software writes the first ``pc`` (``entry``) into
  **CONTEXT** (not a DCB Spec Field).
* **fault / call**: hardware writes **resume_pc** into the **caller**
  CONTEXT.
* **enter**: always ``pc ← CONTEXT.pc`` of the target domain.

**Access** — parent creates DCB; child may change its own fields only
through dedicated DCB instructions. Ordinary loads/stores must not
decode DCB ownership. ``parent_dcb`` is hardware-only.

ABI (``reason``/``x``, return status) is ISA/PCS, not DCB.
