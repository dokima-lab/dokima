# Security

Dokima's job includes keeping raw lab data from being changed and results from being mislabelled, so these
count as security problems: sandbox escapes, ways to write to raw files, plugin code running outside the
sandbox, a plugin getting a *Verified* badge it shouldn't have, and file contents being sent anywhere other
than the model the user chose.

Please report them privately through GitHub: **Security → Report a vulnerability** on this repository.
Don't open a public issue. There is no software release yet (the 0.0.0 packages on PyPI and npm only
reserve the names), so there are no supported versions.
