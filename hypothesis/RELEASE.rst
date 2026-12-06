RELEASE_TYPE: patch

The :ref:`Ghostwriter <ghostwriter>` now imports everything a test needs
for arguments annotated with :pypi:`annotated-types` bounds, such as
``Annotated[int, Ge(1)]`` (:issue:`4881`).  The ``functools.partial``
filters in the strategy repr now import :mod:`python:functools` and the
wrapped function, and the metadata in the ``Annotated`` type hint is
written with the module of its class.  Metadata without a valid-syntax
repr drop the type hint, instead of writing a test that fails to run.
