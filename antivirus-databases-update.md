## the problem

Analysis modules (clamav, H1, and soon YARA) need to have their "signatures" or  "rules" or whatever bases updated at a variable rate.

Some issues: 

* past vulnerability (http://seclists.org/fulldisclosure/2016/Jun/69) has shown that the databases update mechanism must be carefully secured...
* databases file format is random (specific binary for clamav, another specific binary for H1, text for YARA...)
* databases must be signed and signature must be verified before being reloaded by the antivirus

## use of HTTPS

Discussion about using HTTPS in freshclam (no consensus obviously):
http://www.gossamer-threads.com/lists/clamav/users/62788

However, support of HTTPS is a must, event if configuration _may_ allow to not use it.

A possibility, that would reduce HTTPS overhead, is to download index files using HTTPS and data files using HTTP.

## APT repo signing

explained in https://wiki.debian.org/SecureApt

a similar mechanism can be used by armadito:

* a base index file that is signed and contains various hashes of other files
* data files and index files that are not signed but hashed

APT root Release file, the only one that is signed, contains hashes of other index files (the Packages files)

## signing with

An extra layer is added by the fact that the overall process must apply to windows **and** linux.

Possible choices:

* gpg, that runs on windows and linux, but this adds another dependency
* openssl on linux, native crypto on windows, both can share the same keys (see https://raymii.org/s/tutorials/Sign_and_verify_text_files_to_public_keys_via_the_OpenSSL_Command_Line.html)

## current implementation

Current implementation, which runs only on windows and must be entirely reviewed, uses JSON as the index files format and the windows native crypto library.

## TODO

* review the current implementation
* design a mechanism that works for both platforms
* support HTTPS and HTTP

