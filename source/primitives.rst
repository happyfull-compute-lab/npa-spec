Primitives
==========

Only two domain-transfer primitives:

``descend(dcb)``
    Enter the domain described by ``dcb`` and **restore the child
    Context**.

    * **First** (FREE): Context is **constructed by the parent**
      (``PC ← entry``, initial GPRs per ABI). ``entry`` is a software
      argument (ISA PCS), **not** a DCB field.
    * **Resume** (LIVE): Context is the **saved** child Context
      (typically after ``ascend`` or a handled FAULT/IRQ).

    Privilege and address view follow the DCB (``ipa``/``ptb``).
    ``descend`` does **not** imply a deprivileged call.

``ascend(reason, x)``
    Save the child Context and transfer to the **parent** (CALL).
    Sole upward primitive.

reason ∈ {SERVICE, RESULT, EXCEPTION, EXIT}

* **CALL** (software): ``ascend`` is a **child → parent call**.
  Return into the child is another ``descend`` (resume). The child
  resumes at the instruction **after ``ascend``** (Context).
* **FAULT / IRQ**: see *Events*. Same Context machinery; landing
  points are ``exc`` / ``irq``, not the child call site.

Service numbers and arguments go in ``x``. **Spec does not pin
registers** (ISA / ABI). Return status of ``descend`` is also ABI.

Not defined: escalate, RETURN, exit-as-third-primitive, ``descend_n``,
manual ``MOV LR``, LR dual-use as entry, parent-side “call site” as a
hardware return target, mandatory ``descend(dcb, entry)`` as the
hot-path name.

first/resume differs only in **Context provenance** (parent-built vs
saved); the primitive is the same. Hardware lifecycle keeps that
transparent to software.
