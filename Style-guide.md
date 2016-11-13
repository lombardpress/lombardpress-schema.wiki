[All this is draft suggestions that is up for discussion and up for revision!]

Key for examples:

 Char | Value 
------|-------
 ·    | Whitespace
 $    | Linebreak 
 »    | Tab

# Indentation

XML-files are indented two spaces.

Wrong:
``` xml
» » » </constraintSpec>$
» » » <valList type="semi" mode="add">$
```

Correct:
``` xml
······</constraintSpec>$
······<valList type="semi" mode="add">$
```


# Whitespace

- Trailing whitespace is discouraged.
- Indented empty lines are discouraged.

Bad:
``` xml
··········</constraintSpec>·$
··········$
··········<valList type="semi" mode="add">·$
```

Good:
``` xml
··········</constraintSpec>$
$
··········<valList type="semi" mode="add">$
```

# Naming

Attribute values use dashes as demarcation (e.g. `@type="conjecture-corrected"`).