<!--
name: "Data: Read text result notText field"
description: "Lists the content and encoding conditions that make Edit and Write refuse a file returned by Read."
ccVersion: "2.1.350"
-->
Set when Edit and Write would refuse the file: it starts with the UTF-16 big-endian byte-order mark (utf16be) or the UTF-32 little-endian one (utf32le), is not valid UTF-8 (not_utf8), has NUL bytes in its first 8 KB (nul), or starts with the UTF-16LE byte-order mark with an odd number of bytes (utf16le_odd_length). Never set for files of 10 MB or more, which Read does not check.
