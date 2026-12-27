Events
======

All NPA events are **Context management**: save an execution stream
that does not observe the transfer, run a handler, then restore or
migrate that stream.

Three classes only:

.. list-table::
   :header-rows: 1
   :widths: 12 32 28 28

   * - Class
     - Examples
     - Entry
     - Resume of interrupted
   * - **CALL**
     - ``ascend`` (SERVICE / RESULT / EXIT)
     - parent handler (``exc``)
     - child after ``ascend``
   * - **FAULT**
     - page / fetch / access / permission
     - child ``exc`` if ``edel=1``; else parent ``exc``
     - child ``epc``
   * - **IRQ**
     - timer / device / IPI (async)
     - ``irq`` instance entry
     - child ``epc``

* **CALL** is intentional and sequential (child calls the parent).
* **FAULT / IRQ** are passive (“unexpected”) for the interrupted stream.
* ``edel=1 && exc≠0``: FAULT stays in the **child** ``exc``; else the
  fault is equivalent to ``ascend(EXCEPTION)`` (parent ``exc``).
* ``edel`` is parent-owned at create. Delegation ≠ privilege;
  unauthorized access fails.

There is **no** hardware “parent call site” return target. Parent
resume of the child is always another ``descend``.
