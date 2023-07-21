Lict design
===========

A Lict combines the order of a list with the ability to look up an
entry by key.
We can use the same key more than once, so we need to keep track of
the position of each entry.


One pair per entry
------------------

A Lict is a finite, ordered sequence of **pairs**.
Each pair has two slots called **meta** and **data**.
We often use meta as a key and data as its value.
Both slots follow the same rules.
Either can hold a Python object or be absent.

=================================  ==========  ========
Entry                              Meta        Data
=================================  ==========  ========
A reading of 2                     absent      ``2``
A gain of 2                        ``"gain"``  ``2``
A gain with no reading yet         ``"gain"``  absent
A gain explicitly set to ``None``  ``"gain"``  ``None``
=================================  ==========  ========

This gives named and unnamed entries the same representation.
A pair with both slots absent still occupies one position.
An empty Lict has no pairs.


Two readings with the same name
-------------------------------

Suppose we record a receiver's gain before each observation.
We measure a gain of 2, change the frequency, and then measure a gain
of 3.

========  ===============  =======
Position  Meta             Data
========  ===============  =======
0         ``"gain"``       ``2``
1         ``"frequency"``  ``230``
2         ``"gain"``       ``3``
========  ===============  =======

A dictionary would keep only the last gain.
A Lict keeps all three pairs.
We can read the second entry by position, find the last gain by name,
or collect every gain in the order we recorded it.
Even two identical pairs occupy separate positions.


Editing one occurrence
----------------------

If the second gain was actually 4, we replace the data at position 2.
If we measured 4 in a later observation, we insert another pair after
that position.
The first operation corrects a reading and the second extends the
record.

Each of these edits returns a new sequence.
The original still records the gains 2 and 3.
Both sequences can reuse the unchanged pairs because each pair keeps
its original slot references.

Immutability applies to the sequence and its pairs.
Python still controls the objects in their slots.
If two entries refer to the same list, appending to that list affects
what we see through both entries.
