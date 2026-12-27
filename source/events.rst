Events
======

All NPA events are **domain transfer** (``current_dcb`` + DCB entry
vectors). Saving ``pc``/``sp``/GPRs is **ISA** work, not a Spec Context.

Three classes only:

.. list-table::
   :header-rows: 1
   :widths: 12 32 28 28

   * - Class
     - Examples
     - Entry
     - Resume (ISA ``pc``)
   * - **CALL**
     - ``ascend`` (SERVICE / RESULT / EXIT)
     - ``parent_dcb`` → ``exc``
     - child after ``ascend`` (software/ABI)
   * - **FAULT**
     - page / fetch / access / permission
     - child ``exc`` if ``edel=1``; else parent ``exc``
     - child faulting ``pc`` (ISA)
   * - **IRQ**
     - timer / device / IPI (async)
     - ``irq`` instance entry
     - child interrupted ``pc`` (ISA)

* **CALL** is intentional (child → parent). Parent re-enters the child
  with ``descend``; NPA does not auto-return to a parent call site.
* **FAULT / IRQ** are passive for the interrupted stream.
* ``edel=1 && exc≠0``: FAULT stays in the child ``exc``; else it is
  ``ascend(EXCEPTION)`` (parent ``exc``).
* ``edel`` is parent-owned at create. Delegation ≠ privilege.

``parent_dcb`` in the DCB is **hardware-only** (filled on ``descend``,
read on ``ascend``). Software and the child cannot observe it.
