Primitives
==========

Only two domain-transfer primitives. NPA state they touch is **only**
``current_dcb`` and the DCB object (including hardware ``parent_dcb``).

``descend(dcb, entry)``
    Enter the domain described by ``dcb``.

    1. ``DCB.parent_dcb ← current_dcb`` (hardware).
    2. ``current_dcb ← dcb``.
    3. Install the domain view / vectors from the DCB
       (``ipa``/``ptb``/``edel``/``exc``/``irq``).
    4. First time: **``pc ← entry``** (ISA operand / ABI).
       ``entry`` is **not** a DCB field. Software supplies it like any
       call target (``lr``-style or a dedicated argument register).
    5. Later enters: **``pc ←`` ISA resume point** (software restores
       ``pc``/``sp``/GPRs; NPA does not keep a Context blob).

    Privilege and address view follow the DCB. ``descend`` does **not**
    imply a deprivileged call.

``ascend(reason, x)``
    Transfer to the **parent** domain (CALL upward).

    1. ``p ← current_dcb.parent_dcb`` (hardware load of the DCB).
    2. ``current_dcb ← p``.
    3. ``pc ← p.exc`` (parent exception/service entry).

    ``reason`` ∈ {SERVICE, RESULT, EXCEPTION, EXIT}; payload in ``x``.
    ISA/ABI only. Software saves the child’s ``pc``/``sp``/GPRs if it
    needs the child later (another ``descend``).

Software may ``ascend`` again from the parent’s ``exc`` if the fault
is not handled — hardware walks ``parent_dcb`` again.

Not defined: escalate, RETURN as a third primitive, ``descend_n``,
LR dual-use as ``entry``, a parent “call site” as a hardware return
target, or a Spec-sized Context record.

**ISA alignment**

* ``pc`` / ``sp`` / ``lr`` / GPRs: ISA.
* Domain switch: NPA (``current_dcb`` + DCB).
* Call convention for ``entry``, ``reason``, ``x``: PCS.
