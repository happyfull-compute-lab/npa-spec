Invariants
==========

* **I1–I2** Upward only ``ascend`` (CALL); return is **``ret``**
  (``return_pc`` + ``caller_dcb``), not ``mret``/``sret``.
* **I6** ``current_dcb`` = executing domain (``exc`` owner); CALL
  switches it to the parent handler owner.
* **I3/I18** ``entry`` is not in DCB and not a return point; single
  ``descend(dcb, entry)`` form (``entry`` = ISA/PCS).
* **I4** Spec free of saved_*/long Context/ABI fields. **Only NPA
  register: ``current_dcb``.** ``pc``/``sp``/``lr``/GPRs are ISA.
* **I5** ``parent_dcb`` is hardware-filled on ``descend``; never a
  child-visible field (no ordinary access, not in ``dcb.*``).
* **I11–I12** ptb=0 tightens only; pure INHERIT not wider than parent.
* **I13–I14** edel=0 always ascends; overreach always fails.
* **I15** naming vocabulary (id / parent-child / δ).
* **I16–I17** bind checks absolute id; TERM rejects resume.
* **I19–I20** no task_info in Spec; no bulk DCB rewrites on hot path.
* **I21–I24** lazy memory; bind chain; key ownership; keys out of Spec.
* **I25–I26** csec hidden from root; secure lib is small sec/csec.
* **I27–I28** preempt allowed, snoop denied; masked context for csec.
