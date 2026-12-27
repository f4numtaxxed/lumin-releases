# Lumin releases

Binary distribution channel for the Lumin client. Holds only the compiled,
obfuscated mod jar and its signed release manifest — **no source code**.

The Lumin launcher reads `latest-<mcversion>.txt` and installs the signed jar
when a newer version is published. Every jar is verified against a pinned key,
so a jar that is not signed by Lumin is rejected.

Lumin is paid software. These binaries are the same ones licensed buyers run; a
valid license key is required to sign in and use the client.
