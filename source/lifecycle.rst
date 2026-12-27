Domain lifecycle
================

::

   FREE --descend(first)--> LIVE --ascend(EXIT)--> TERM
      ^                                              |
      +------------- parent reap / reinit -----------+

======  =================================  ==========================
State   descend                             transition
======  =================================  ==========================
FREE    first: ``pc ← entry`` (ISA)        create / reap
LIVE    later: ISA ``pc``/GPRs as software  first descend
        and ISA trap frames dictate
TERM    **reject**                          ascend(EXIT)
======  =================================  ==========================

``descend`` always sets ``current_dcb`` and ``parent_dcb``; it does
not imply a Spec Context blob. Software/ISA own register save.

DCB placement vs ``task_info`` is an OS choice. Lifecycle is hardware-owned,
not a task-state mirror. Hot path: select DCB object + ``descend(dcb)`` only.

Root self-limit
---------------

At boot the root domain may construct its own DCB and **descend once**
into that domain to adopt the same control word (``ipa``/``ptb``/``edel``)
as any other domain. After that, root is not a special unbounded mode
in the Spec model. Reversibility of that step is platform policy.
