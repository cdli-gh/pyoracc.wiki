Welcome to the pyoracc wiki!

This page contains the differing CDLI grammar rules added compared to pyoracc oracc grammar:

1. Fixed parsing of ">>Q000002 colophon"

```
"""link_reference :link_reference REFERENCE"""
```

2. Fixed parsing of "$ seal impression"

```
"""simple_dollar_statement : DOLLAR REFERENCE ID newline"""
```

Note that it is now part of simple dollar statement. Refer [here](http://oracc.museum.upenn.edu/doc/help/editinginatf/primer/structuretutorial/index.html) for more clarification. However, it is still not clear.

3. The version is now handled.
Example : #version: 0.1
```
"""text : text version_protocol"""
"""version_protocol : VERSION ID newline"""
```

More rules will be added to fix these [issues](https://docs.google.com/spreadsheets/d/1Tr98H0cJcFMD6_f6_60aMMt0p93rfnRXUQBDaiwsq_s/edit?usp=sharing).
