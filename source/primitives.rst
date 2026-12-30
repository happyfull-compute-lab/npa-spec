Primitives
==========

One execution-entry primitive plus one upward call:

``enter(dcb)``
    Install domain ``dcb`` and run it.

    1. ``DCB.parent_dcb ← current_dcb`` (hardware).
    2. ``current_dcb ← dcb``.
    3. Install view/vectors from the DCB (``ipa``/``ptb``/``edel``).
    4. ``pc ← dcb.CONTEXT.pc``.

    Software fills **CONTEXT.pc** (``entry``) at create. After a
    fault/call, CONTEXT.pc holds **resume_pc**. There is **no** ``pc``
    operand on the hot path; probe may pass ``entry`` as an override
    that writes CONTEXT (optional).

``ascend(reason, x)``
    **CALL** to the parent domain (run its ``exc``).

    1. Caller **CONTEXT.pc ←** resume (after ``ascend``).
    2. ``parent.child ←`` caller (or equivalent return link).
    3. ``current_dcb ← parent_dcb`` (``exc`` owner).
    4. ``pc ← parent.exc``.

reason ∈ {SERVICE, RESULT, EXCEPTION, EXIT}; payload in ``x`` (ABI).

**Return (``ret``)**
    Same path as ``enter``: **``enter(caller_dcb)``**
    with ``pc`` from that domain’s CONTEXT. **No ``mret``/``sret``.**

Fault / IRQ
    Hardware writes **resume_pc** into the interrupted domain CONTEXT
    (or CONTEXT of the caller when the handler is another domain), then
    ``enter``/``pc`` to ``exc``/``irq``.

**ISA**: GPR/``sp``/flags stay compiler-visible. NPA does not define a
long register file; CONTEXT is the NPA snapshot.

Not defined: escalate, RETURN as a third primitive, ``descend_n``,
LR dual-use as ``entry``, mret/sret, machine/supervisor/EL names.
