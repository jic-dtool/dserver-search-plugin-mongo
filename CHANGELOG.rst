CHANGELOG
=========

This project uses `semantic versioning <http://semver.org/>`_.
This change log uses principles from `keep a changelog <http://keepachangelog.com/>`_.

[0.5.1] - 2026-11-30
--------------------

Fixed
^^^^^

- Datasets whose README contains an unquoted date or timestamp (e.g.
  ``date: 2023-01-09``) could not be registered:
  ``bson.errors.InvalidDocument: cannot encode object: datetime.date``.
  ``readme_parsed`` now stores dates and timestamps as ISO 8601 strings, as
  written in the README; non-string keys and integers beyond 64 bit become
  strings, sets become lists. The README itself is still stored verbatim

[0.5.0] - 2026-11-30
--------------------

Changed
^^^^^^^

- **Breaking:** Dropped support for Python 3.7–3.9; minimum is now Python 3.10
- Requires ``dservercore>=0.23.0`` (tag/annotation/README editing and the
  ``uploaded_by`` filter rely on it) and ``PyYAML``
- Build system changed from ``setuptools`` to ``hatchling`` with
  ``hatch-vcs``; the version is still derived from git tags
- CI tests Python 3.10–3.13 against MongoDB 5.0–8.0
- Test MongoDB URI is configurable via the ``TEST_MONGO_URI`` environment
  variable (default: ``mongodb://localhost:27017/``)

Added
^^^^^

- ``set_tags``, ``set_annotations`` and ``set_readme`` methods, so that tag,
  annotation and README edits made through dservercore's routes are reflected
  in search results
- ``uploaded_by`` search filter key (matches the authenticated uploader
  recorded by dservercore at registration)
- The README is additionally stored parsed as YAML under ``readme_parsed``
  (``null`` if it is not a YAML mapping) to enable structured queries over
  README content, e.g. by the dependency graph plugin. Datasets registered
  with earlier versions lack this field until they are re-registered.

[0.4.2]
-------

Added
^^^^^

- Automated github release
- Zenodo integration
- Trusted publishing on PyPI

[0.4.0]
-------

Changed
^^^^^^^

- Changed dependency from ``dtool_lookup_server`` to ``dservercore``.

[0.3.0]
-------

Added
^^^^^


Changed
^^^^^^^

- Replace ``setup.py`` by ``pyproject.toml``
- Rebranded from dtool-lookup-server to dserver
- Added sorting and pagination

Deprecated
^^^^^^^^^^


Removed
^^^^^^^


Fixed
^^^^^


Security
^^^^^^^^


