Primitives
==========

Only two:

``descend(dcb)``
    Enter child domain. First time (FREE): PC ← ``entry``, a
    software-supplied first-PC argument (ISA PCS), **not** a DCB
    field. Resume (LIVE): PC ← Context; ``entry`` is ignored.
    Privilege and address view follow the DCB (``ipa``/``ptb``);
    descend does **not** imply deprivileged call.

``ascend(reason, x)``
    Enter parent exception/service entry. Sole upward primitive.

reason ∈ {SERVICE, RESULT, EXCEPTION, EXIT}

Service numbers and args go in ``x`` (ABI). Spec does not pin registers.

Not defined: escalate, RETURN, exit-as-third-primitive, ``descend_n``,
manual ``MOV LR``, LR dual-use as entry, mandatory
``descend(dcb, entry)`` as the hot-path name.

first/resume is **transparent** to software (hardware lifecycle).
