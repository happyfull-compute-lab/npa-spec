Domain lifecycle
================

::

   FREE --descend(first)--> LIVE --ascend(EXIT)--> TERM
      ^                                              |
      +------------- parent reap / reinit -----------+

======  =================================  ==========================
State   descend                             transition
======  =================================  ==========================
FREE    first: restore **parent-built**     create / reap
        Context (``entry`` + ABI regs)
LIVE    resume: restore **saved** Context  first descend
TERM    **reject**                          ascend(EXIT)
======  =================================  ==========================

``descend`` is always “enter child and restore Context”; first vs
resume is only **where Context came from**.

DCB placement vs ``task_info`` is an OS choice. Lifecycle is hardware-owned,
not a task-state mirror. Hot path: select DCB object + ``descend(dcb)`` only.

Root self-limit
---------------

At boot the root domain may construct its own DCB and **descend once**
into that domain to adopt the same control word (``ipa``/``ptb``/``edel``)
as any other domain. After that, root is not a special unbounded mode
in the Spec model. Reversibility of that step is platform policy.
