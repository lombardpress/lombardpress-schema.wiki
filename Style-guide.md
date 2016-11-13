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
<revisionDesc status="draft">$
» <listChange>$
» » <change when="2015-11-11" status="draft" n="0.0.0">$
» » » <p>Created file for the first time.</p>$
» » </change>$
» </listChange>$
</revisionDesc>$
```

Correct:
``` xml
<revisionDesc status="draft">$
··<listChange>$
····<change when="2015-11-11" status="draft" n="0.0.0">$
······<p>Created file for the first time.</p>$
····</change>$
··</listChange>$
</revisionDesc>$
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