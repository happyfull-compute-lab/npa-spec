Events
======

All NPA events are domain control transfer (``current_dcb`` + DCB
vectors). Saving ``pc``/``sp``/GPRs is **ISA** work.

.. list-table::
   :header-rows: 1
   :widths: 12 32 28 28

   * - Class
     - Examples
     - Entry
     - ``ret`` / resume
   * - **CALL**
     - ``ascend`` (SERVICE / RESULT / EXIT)
     - ``parent_dcb.exc`` (parent executes; ``current_dcb``←parent)
     - ``return_pc`` + ``current_dcb``←``caller_dcb``
   * - **FAULT**
     - page / fetch / access / permission
     - child ``exc`` if ``edel=1``; else parent ``exc``
     - faulting ``pc`` (ISA); domain restored as above
   * - **IRQ**
     - timer / device / IPI (async)
     - ``irq`` instance entry
     - interrupted ``pc`` (ISA)

* **CALL** is a function call into the parent; the parent returns with
  **``ret``** (not ``mret``).
* **FAULT / IRQ** are passive; their return restores the interrupted
  ISA state and ``current_dcb`` the same way (call frame / trap frame).
* ``edel=1 && exc≠0``: FAULT stays in the child ``exc``.
* ``parent_dcb`` is hardware-only (filled on ``descend``).

There is **no** ``mret``/``sret`` and no machine/supervisor/EL naming
in NPA.
