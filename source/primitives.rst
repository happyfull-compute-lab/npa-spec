Primitives
==========

Only two domain-transfer primitives. NPA state: **``current_dcb``**
and the DCB object (including hardware ``parent_dcb``). ISA owns
``pc``/``sp``/``lr``/GPRs.

``current_dcb``
    The domain that is **currently executing** (owner of the running
    ``exc`` / code). Not the same as “interrupted ISA Context” — that
    lives in the ISA trap frame / call frame.

``descend(dcb, entry)``
    Enter the domain described by ``dcb`` (install view/vectors).

    1. ``DCB.parent_dcb ← current_dcb`` (hardware).
    2. ``current_dcb ← dcb``.
    3. First: ``pc ← entry`` (ISA operand / ABI). Later: software may
       pass ``entry=0`` (domain-only) and set ``pc`` itself, or pass
       the resume ``pc`` as ``entry``.

``ascend(reason, x)``
    **CALL** to the parent: run the parent’s ``exc`` as a function.

    1. Push CALL frame: ``return_pc`` (= after ``ascend``),
       ``caller_dcb`` (= ``current_dcb``).
    2. ``current_dcb ← parent_dcb`` (the ``exc`` owner).
    3. ``pc ← parent_dcb.exc``.

reason ∈ {SERVICE, RESULT, EXCEPTION, EXIT}; payload in ``x`` (ABI).

Return from the parent function (**``ret``**)
    **No ``mret`` / ``sret`` in NPA.** Returning to the caller domain:

    1. ``pc ← return_pc``
    2. ``current_dcb ← caller_dcb``

    Probe form: ``descend(caller_dcb, return_pc)`` (same enter
    primitive). Software sees a normal function return.

``mret``/``sret`` and privilege-level returns are **not** NPA
instructions. Names such as machine/supervisor/EL0–3 are not Spec
concepts.

Not defined: escalate, RETURN as a third primitive, ``descend_n``,
LR dual-use as ``entry``, long Spec Context records.

**ISA alignment**

* ``pc`` / ``sp`` / ``lr`` / GPRs: ISA / PCS.
* Domain switch and call-return: NPA (``current_dcb`` + DCB).
* ``entry``, ``reason``, ``x``, status: PCS.
