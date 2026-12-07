Spilo 18 WAL-G credentials fix
============================

This image is based on Zalando Spilo 18 ``4.1-p2`` and includes a backport
of the WAL-G credentials fix.

- `Spilo issue #1211: WAL-G prefix overwrites credentials <https://github.com/zalando/spilo/issues/1211>`_
  describes the regression. Spilo copies the storage prefix into
  ``GOOGLE_APPLICATION_CREDENTIALS`` or ``AWS_ACCESS_KEY_ID``.
- `Upstream fix in Spilo PR #1213 <https://github.com/zalando/spilo/pull/1213>`_
  removes the obsolete prefix copy. See the
  `upstream commit <https://github.com/zalando/spilo/commit/e46761eb51e6a8807c6e1ff17dd1a53521e7a78e>`_
  and the
  `4.1-p2 source script <https://github.com/zalando/spilo/blob/4.1-p2/postgres-appliance/scripts/configure_spilo.py>`_.
  The build packages the patched `scripts/configure_spilo.py <scripts/configure_spilo.py>`_
  directly into the image.
