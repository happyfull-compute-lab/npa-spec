NPA — Nested Privilege Architecture
===================================

**NPA** (formerly RPA) decouples privilege management from fixed ISA levels
into a memory-resident domain tree with two symmetric primitives:
``descend`` and ``ascend``.

This site is the **official specification** (draft v0.3). Implementation
algorithms (crypto, root-trust storage, protocols) are out of scope.

.. toctree::
   :maxdepth: 2
   :caption: Contents

   overview
   naming
   primitives
   lifecycle
   dcb
   events
   memory
   security
   invariants

Status
------

* Theory frozen for implementation probes (see ``npa`` research repo).
* QEMU probe feedback applied: DCB Spec layout without ``entry``;
  first PC is an ISA-PCS argument; ``descend`` is not a deprivileged call.
* Event model: CALL / FAULT / IRQ; CALL is child→parent ``ascend``;
  child re-entry is ``descend``. DCB = one domain control word,
  parent-created; child fields via dedicated DCB instructions.
* Domain object = **DCB + CONTEXT** (one pair per domain). **enter(dcb)**
  is the single execution path (first ``entry`` lives in CONTEXT).
  ``ascend`` is CALL into ``parent.exc``; **ret = enter(caller_dcb)**.
  No ``mret``/``sret``. One domain runs at a time per hart.
* Corrections discovered in pysim/QEMU/gem5 follow: discuss → revise → record.

HTML drafts
-----------

* ``_static/NPA_SPEC_DRAFT.html`` — full draft with diagrams
* ``_static/NPA_SPEC_BRIEF.html`` — one-page summary
