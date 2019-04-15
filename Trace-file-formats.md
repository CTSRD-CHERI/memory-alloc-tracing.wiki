There are three types of trace lines:
* comments: lines beginning with #; as file headers they are used to describe the format(s) of the lines in the file 
* call trace: `timestamp<tab>call-stack<tab>call-name<tab>args<tab>result`; multiple call-stack frames are separated by spaces; multiple arguments (args) are separated by spaces
* address-space sample: `timestamp<tab>addr-space-size<tab>addr-space-to-sweep`

There are two types of file-name formats:
* \*-run-info-\* files intermix call trace lines with address-space sample lines in timestamp order
* \*-malloc-trace-\* files contain only call traces

XXX-LPT-15/04/2019 This information is somewhat out of date..