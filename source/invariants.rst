Invariants
==========

* **I1–I2** Upward only ``ascend`` (CALL); return is ``enter(caller_dcb)``
  using that domain **CONTEXT**. No ``mret``/``sret``.
* **I3/I18** ``entry`` is not a DCB Spec Field; create writes **CONTEXT.pc**.
  Single ``enter(dcb)`` form on the hot path.
* **I4** Spec free of long Context files / ABI fields. NPA: **DCB + CONTEXT
  (per domain) + ``current_dcb``**. GPR/``sp`` are ISA.
* **I5** ``parent_dcb`` is hardware-filled; never child-visible.
* **I6** ``current_dcb`` = executing domain; one domain runs at a time
  per hart; peer domains are not concurrent on that hart.
* **I11–I12** ptb=0 tightens only; pure INHERIT not wider than parent.
* **I13–I14** edel=0 always ascends; overreach always fails.
* **I15** naming vocabulary (id / parent-child / δ).
* **I16–I17** bind checks absolute id; TERM rejects resume.
* **I19–I20** no task_info in Spec; no bulk DCB rewrites on hot path.
* **I21–I24** lazy memory; bind chain; key ownership; keys out of Spec.
* **I25–I26** csec hidden from root; secure lib is small sec/csec.
* **I27–I28** preempt allowed, snoop denied; masked context for csec.
