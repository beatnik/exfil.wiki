# Welcome to the exfil wiki!
I have listed a few Proof of Concepts on how to exfil data through the HTTP header. Currently 2 sets of scripts are listed. 
1. Anna and Boris: A very basic implementation of using the etag header to exfil hex encoded data to a remote web server process.
2. Ethel and Julius: A slightly improved implementation of Anna and Boris, now using encryption (Rijndael in current set but any CBC cipher should work). Same type of custom web server process is required.

More information is included as comments in the code.
All code is written in Perl and uses minimal additional libraries. Mojolicious is relatively lightweight. Crypt::CBC and Crypt::Rijndael may be slightly heavier but shouldn't be too much of a problem getting installed.

The idea behind this proof of concepts scripts is obviously not new. Exfil applications have been around for ever and quite a few exfil over HTTP tools exist. This implementation is more of an experiment. Over time, I plan to release a more complete set of scripts, that will mimic normal web serving behavior (generating genuine-looking data from the server side, implement different calls, etc).