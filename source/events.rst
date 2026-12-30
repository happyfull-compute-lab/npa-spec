Events
======

All NPA events are domain control transfer (current_dcb + DCB vectors).
Saving GPR/sp is ISA work. CONTEXT holds resume_pc (and status).

.. list-table::
   :header-rows: 1
   :widths: 12 32 28 28

   * - Class
     - Examples
     - Entry
     - Return
   * - **CALL**
     - ascend (SERVICE / RESULT / EXIT)
     - parent.exc (parent executes; current_dcb becomes parent)
     - enter(caller_dcb); pc from caller CONTEXT
   * - **FAULT**
     - page / fetch / access / permission
     - child exc if edel=1; else parent exc
     - CONTEXT.resume_pc of the interrupted domain
   * - **IRQ**
     - timer / device / IPI (async)
     - irq instance entry
     - CONTEXT.resume_pc of the interrupted domain

* **CALL** is a function call into the parent; return is enter(caller),
  not mret/sret.
* **FAULT / IRQ** write resume_pc into CONTEXT, then run exc/irq.
* edel=1 and exc!=0: FAULT stays in the child exc.
* parent_dcb is hardware-only (filled on enter).

One domain runs at a time on a hart; peer domains are switched by
software. There is no mret/sret and no machine/supervisor/EL names.
