Empirical observations after a libartpalette ABI change:

Run the requested command to generate new ABI files under current/64/.../source-based/...

The generated files are huge, and will take a while to generate. They include far more than the
actual ABI. (Maybe this could be improved with a different setting of the header-abi-dumper
scope?) The diffs are also likely to be huge, since the files mention the version of the generating
compiler in many places. All of this seems OK for downstream use.

These files mention the phrase "linker_set_key" many times. This currently (4/2/2026)
causes "private key checker", implicitly run by repo upload to fail with a complaint that you
are uploading a private encryption key, which you are not. This can be disabled by adding
"-o nokeycheck" to the "repo upload" command. See b/499025347 for further updates.
