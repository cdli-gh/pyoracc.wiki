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

4. The query (?) symbol after ID in text statement is now handled. 
Example : &P001055 = ATU 5, pl. 038, W 9123,?
```
"""text_statement : AMPERSAND ID EQUALS ID newline
                            | AMPERSAND ID EQUALS ID QUERY newline """
```

5. The query (?) symbol after link reference is now handled. 
Example : >>Q000023 026 ?
```
"""link_reference : link_reference ID
                          | link_reference COMMA ID
                          | link_reference REFERENCE
                          | link_reference ID QUERY"""
```

6. The '@edge' is handled now.
'''surface_specifier  : OBVERSE
                              | REVERSE
                              | LEFT
                              | RIGHT
                              | TOP
                              | BOTTOM
                              | EDGE'''
"""milestone_name : CATCHLINE
                          | COLOPHON
                          | DATE
                          | SIGNATURES
                          | SIGNATURE
                          | SUMMARY
                          | WITNESSES"""

More rules will be added to fix these [issues](https://docs.google.com/spreadsheets/d/1Tr98H0cJcFMD6_f6_60aMMt0p93rfnRXUQBDaiwsq_s/edit?usp=sharing).
