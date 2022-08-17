This is the Annotated ModuleManager Reference Manual for ModuleManager 4.2.2 — The Heatwave Edition (2022-06-18).

All references to _The Unicode Standard_ are to version TODO(egg): figure out which version KSP uses.

In this document, sets of characters are described in the UnicodeSet notation defined in the [“Unicode Sets” section](https://www.unicode.org/reports/tr35/#Unicode_Sets) of Unicode Technical Specification #35, _Unicode Locale Data Markup Language_.

Regular expressions are .NET regular expressions.

A character is a code point which is not in [`[:General_Category=Surrogate:]`](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AGeneral_Category%3DSurrogate%3A%5D&g=&i=).

> **Note:** this is distinct from a C# `char`, which is a UTF-16 code unit.

> **Ramification:** Under this definition, a [noncharacter code point](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3ANoncharacter_code_Point%3A%5D&g=&i=) is a character.

> **To be honest:** KSP can read configuration files with unpaired surrogates, and `ConfigNode` objects can be directly constructed with unpaired surrogates. However, KSP saves configuration files in UTF-8, so such configurations cannot be saved.

Words in bold in the syntax are matched using the case-insensitive comparison of the .NET invariant culture.

> **Example:** `:Firﬆ` matches `:` **first**.

> **Ramification:** case-insensitive comparison according to .NET’s invariant culture is not equivalent to caseless matching as defined in definition D144 of _The Unicode Standard_: Neither `:Firſt` nor `:Firﬅ` match `:` **first**. See the [“Casing” section](https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-6.0#casing) in the .NET documentation for the String class.

# Game database

The game database is a set of UrlFiles.

An _UrlFile_ consists of a path and a sequence of ConfigNodes.

A _ConfigNode_ consists of an identifying sequence of characters, an optional tagging sequence of characters, a sequence of ConfigNode values, and a sequence of ConfigNodes.

> **Note:** in the `ConfigNode` class, the identifying sequence of characters is called `name`, and the tagging sequence of characters is called `id`. However, the name `name` leads to confusion as a ConfigNode value which associates `name` to some sequence of characters is specially treated by both KSP and ModuleManager.

A _ConfigNode value_ is an association of a sequence of characters to another.

# Configuration files

The game database is constructed from one or more configuration_files.

The text of a configuration_file is a sequence of separate lexical elements. Each lexical element is formed from a sequence of characters, and is either a line_terminator, a delimiter, a node_separator, an identifier, a string, or a comment.

> TODO(egg): This is wrong; `node_separator`s aren’t lexical elements, because you can’t insert arbitrary spaces between them and a subsequent node_separator (and the `id`). Rewrite this section to take this madness into account.

A _space_ is a character in [`[[:White_Space:]-[\r\n]]`](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%5B%3AWhite_Space%3A%5D-%5B%5Cr%5Cn%5D%5D&g=&i=). ` ` is the character [U+0020 SPACE](https://util.unicode.org/UnicodeJsps/character.jsp?a=+&B1=Show).

One or more spaces are allowed between any two adjacent lexical elements, or before the first of a configuration file.

A _line_terminator_ is either a LINE FEED, a CARRIAGE RETURN, the sequence (CARRIAGE RETURN, LINE FEED), or the end of the file.

A _delimiter_ is any of the following characters: `{` `}` `=`.

a _node_separator_ is any of the following characters: `(` ` ` `)`

A _value_identifier_ is a nonempty sequence of characters neither starting nor ending with a space which contains none of `{`, `}`, `=`, `//`, nor a line_terminator.

A _node_identifier_ is a nonempty sequence of characters neither starting nor ending with a space which contains none of `{`, `}`, `=`, `//`, ` `, `(`, `)`, nor a line_terminator.

A _string_ is a sequence of characters neither starting nor ending with a space which contains none of `{`, `}`, `//`, nor a line_terminator.

> **Note:** A string may be empty.

A _comment_ is a sequence of characters starting with `//` and extending to the next line_terminator.

## Syntax

configuration_file ::= { _top_level_\_node | end_of_line }  
configuration ::= { node | value | end_of_line }  
node_identity ::= { node_separator } _node_\_identifier [ node_separator { node_separator } _id_\_node_identifier { node_separator } ]  
node ::= [ node_identity ] { end_of_line } `{` configuration `}`  
value ::= [ value_identifier ] `=` string  
end_of_line ::= [ comment ] line_terminator  


> **To be honest:** A configuration_file can also contain unpaired right curly brackets and top-level values. A configuration or configuration_file can also contain *dangling identifiers*,  that is, identifiers that are neither part of a node nor a value.
>
> Unpaired right curly brackets, top-level values, and dangling identifiers have no effect on the meaning of a configuration file.
>
> Nodes can be terminated by the end of the file instead of `}`.  Such nodes behave as if the appropriate `}` were inserted at the end of the file.
>
> These anomalies can be incorporated into the grammar as follows:
> 
> end_of_line_sequence ::= end_of_line { end_of_line }  
> dangling_identifier_sequence ::= _dangling_\_value_identifier end_of_line_sequence { _dangling_\_value_identifier end_of_line_sequence }  
> configuration_file ::= { _top_level_\_node | end_of_line | _top_level_\_value | _dangling_\_`}` } [ dangling_identifier_sequence | incomplete_node ]  
> configuration ::= { node | value | end_of_line }  [ dangling_identifier_sequence ]  
> node_identity ::= [ dangling_identifier_sequence ] { node_separator } _node_\_identifier [ node_separator { node_separator } _id_\_node_identifier [ node_separator { node_separator } _dangling_\_value_identifier ] ]  
> incomplete_node ::= [ node_identity ] { end_of_line } `{` incomplete_configuration  
> incomplete_configuration ::= { node | value | end_of_line } [ dangling_identifier_sequence | incomplete_node ]  
> value ::= [ [ dangling_identifier_sequence ] _value_\_identifier] `=` string  

> **Ramification:** Any sequence of characters is a valid configuration_file.

## Semantics

Comments have no effect on the meaning of a configuration file.

### Stock game database

In the absence of ModuleManager, The UrlFiles of the game database are constructed directly from the configuration_files; their paths are those of the physical files.

The sequence of ConfigNodes of an UrlFile is constructed from the top-level nodes in the configuration_file in the order in which they appear, each ConfigNode being identified by the node_identifier of the corresponding top-level node, and tagged with its _id_\_node_identifier if present.

The sequence of ConfigNodes of a ConfigNode is constructed from the sequence of nodes in the configuration of the node from which ConfigNode is constructed, in the order in which they appear, each ConfigNode being identified by the node_identifier of the corresponding node, and tagged with its _id_\_node_identifier if present.

The sequence of ConfigNode values of a ConfigNode is constructed from the sequence of values in the configuration of the node from which ConfigNode is constructed, in the order in which they appear, each ConfigNode value being the association of its _value_\_identifier to its string.

> **Note:** While the id_node_identifier is preserved when saving a node that has one, there is no known use for that feature.

> **Note:** ModuleManager discards ids.

> **Discussion:** ModuleManager discards ids because [it reimplements ConfigNode copy](https://github.com/sarbian/ModuleManager/blob/838677db5f2d2c17c1ce653489a3caa974110009/ModuleManager/Extensions/ConfigNodeExtensions.cs#L17-L29) and does not copy the ids.

> **Note:** While the ordering of nodes and the ordering of values has an effect on the game database, the ordering of nodes and values with respect to each has no effect on the game database.

> **Example:** The following configuration_files are equivalent.
> <table>
> <tr>
> <td>
>
> ```
> N {
>   N1 {}
>   v1 = x
>   v2 = y
>   N2 {}
> }
> ```
>
> </td>
> <td>
>
> ```
> N {
>   v1 = x
>   v2 = y
>   N1 {}
>   N2 {}
> }
> ```
>
> </td>
> </tr>
> </table>

# ModuleManager

In the presence of ModuleManager, a node or a value can be _ill-formed_.

An ill-formed node or value has no effect on the game database, and causes ModuleManager to emit an error message.

A top-level node is ill-formed unless its _node_\_identifier is either an insert_node_identifier or a patch_identifier:

insert_node_identifier ::= primary_tag { `:` needs_tag }  
patch_identifier ::= command primary_tag [ `[` name_specification `]` ] { `:` qualifying_tag }  
qualifying_tag  ::= pass_specifier | needs_tag | has_tag  
needs_tag ::= **needs** `[` needs_expression `]`  
has_tag ::= **has** `[` constraint_expression `]`  
pass_specifier ::= universal_pass_specifier | mod_pass_specifier `[` _mod_\_tag_value `]`  
universal_pass_specifier ::= **first** | **final**  
mod_pass_specifier ::= **before** | **for** | **after** | **last** 

The primary_tag of an insert_node_identifier cannot begin with a command.

> **To be honest:** ModuleManager allows for redundant colons, tag trailers, unrecognized tags, and tag values on universal pass specifiers.
> These have no effect on the game database; a warning is emitted if they are present.
>
> This can be incorporated into the grammar as follows:
>
> insert_node_identifier ::= primary_tag { `:` { `:` } needs_tag [ trailer ] | unrecognized_tag }  { `:` }  
> patch_identifier ::= command primary_tag [ `[` name_specification `]` ] { `:` qualifying_tag }  { `:` }  
> qualifying_tag  ::= pass_specifier | needs_tag [ trailer ] | has_tag  [ trailer ]  
> pass_specifier ::= universal_pass_specifier [ [ _unused_\_tag_value ] [ trailer ] ] | mod_pass_specifier `[` _mod_\_tag_value `]`  [ trailer ]  

## Insert nodes

A top-level node is an _insert node_ if its _node_\_identifier is an insert_node_identifier.

If the insert_node_identifier of an insert node contains more than one **needs** tag, only the first one is taken into account; [a warning is emitted](https://github.com/sarbian/ModuleManager/blob/838677db5f2d2c17c1ce653489a3caa974110009/ModuleManager/Patches/ProtoPatchBuilder.cs#L111-L224).

> **Discussion:** The class backing insert nodes in ModuleManager is called `InsertPatch`. However an insert node does not [count as a patch](https://github.com/sarbian/ModuleManager/blob/838677db5f2d2c17c1ce653489a3caa974110009/ModuleManager/Patches/InsertPatch.cs#L15) and [is not a patch](https://github.com/sarbian/ModuleManager/blob/838677db5f2d2c17c1ce653489a3caa974110009/ModuleManager/Patches/ProtoPatchBuilder.cs#L36).

## Patches

A top-level node is a _patch_ if its _node_\_identifier is a patch_identifier.  The command at the start of that that patch_identifier is the command of the patch.

A patch is ill-formed unless it is an edit patch, a delete patch, or a copy patch.

If the patch_identifier of a patch contains more than one pass specifier, only the first one is taken into account; [a warning is emitted](https://github.com/sarbian/ModuleManager/blob/838677db5f2d2c17c1ce653489a3caa974110009/ModuleManager/Patches/ProtoPatchBuilder.cs#L111-L224).

If the patch_identifier of a patch contains more than one **needs** tag, only the first one is taken into account; [a warning is emitted](https://github.com/sarbian/ModuleManager/blob/838677db5f2d2c17c1ce653489a3caa974110009/ModuleManager/Patches/ProtoPatchBuilder.cs#L111-L224).

If the patch_identifier of a patch contains more than one **has** tag, only the first one is taken into account; [a warning is emitted](https://github.com/sarbian/ModuleManager/blob/838677db5f2d2c17c1ce653489a3caa974110009/ModuleManager/Patches/ProtoPatchBuilder.cs#L84).

### Edit patches

An _edit patch_ is a patch whose command is `@`.

An edit patch whose configuration contains a node with the _node_\_identifier `MM_PATCH_LOOP` is a _loop patch_.

### Delete patches

A _delete patch_ is a patch whose command is a delete_command.

The configuration of a delete patch has no effect on the game database.

### Copy patches

A _copy patch_ is a patch whose command is a copy_command.

## Instructions

The values and nodes in the configuration of an edit patch, copy patch, or node_instruction are _value_instruction_&zwj;s and _node_instruction_&zwj;s respectively.

value_instruction ::= value_insertion | value_replacement | value_edition | value_copy | value_deletion | value_creation | renaming | external_mutation

value_insertion  ::= _literal_\_restricted_wildcard [`,` index ] `=` right_hand_side

value_replacement ::= `%` restricted_identifier `=` right_hand_side

value_edition ::= `@` restricted_wildcard [`,` index ] [ `[` list_index [ `,` separator ]  `]` ] operator right_hand_side

value_copy ::= copy_command restricted_wildcard  [`,` index ] [ `[` list_index [ `,` separator ]  `]` ] operator right_hand_side

value_deletion ::= delete_command restricted_wildcard  [`,` index ] `=` _ignored_\_string

value_creation ::= `&` restricted_identifier `=` right_hand_side

renaming ::= `|` _ignored_\_restricted_wildcard `=` string

external_mutation ::= `*` value_path `=` string | `*` value_path numeric_operator decimal_literal

> **To be honest:** Any value_instruction may contain a list indexing clause, which is ignored except in a value_edition or value_copy.  Any value_instruction other than an external_mutation, value_edition, or value_copy may use an operator other than `=`, which is treated as if it were `=`.

> **Discussion:** Versions of ModuleManager prior to ModuleManager 3.0.7 — It's Dangerous to go Alone! Take those Cats with you (2018-05-05) would treat a value_insertion, value_replacement, value_deletion, or value_creation with an operator other than `=` as ill-formed. A fix to the operator parsing code broke this behaviour.

A _restricted_wildcard_ is a sequence of characters matching the regular expression `[\w\&\-\.\?\*\#+/^!\(\) ]+(,[^*\d][\w\&\-\.\?\*\(\) ]*)*`.

A _restricted_identifier_ is a restricted_wildcard which does not contain the characters `*` or `?`.

node_instruction ::= 

## Expressions

conjunction_operator ::= `,` | `&`  

### Needs

needs_expression ::= needs_clause { conjunction_operator needs_clause }  
needs_clause ::= needs_literal { `|` needs_literal }  
needs_literal ::= [ `!` ] needs_atom  

### Constraints

constraint_expression ::= constraint { conjunction_operator constraint }  
constraint ::= node_constraint | value_constraint  
node_constraint ::= node_determinative identifier_constraint [ `[` name_constraint `]` ] [ `:HAS[` constraint_expression `]` ]  
value_constraint ::= value_determinative identifier_constraint `[` value_constraint `]`  
node_determinative ::= `@` | `!`  
value_determinative ::= `#` | `~`  

> **Note:** `HAS` is case-sensitive within a constraint_expression, whereas it is case-insensitive in a patch_identifier.

> **To be honest:** A constraint can also be a sequence of characters that does not start with a determinative, in which case it is unsatisfied.

> **Ramification:** Since this causes any enclosing constraint to be unsatisfied, the behaviour on the game database is the same as if the node were ill-formed, except that no error nor warning is emitted.

> **To be honest:** A value_constraint can have a `:HAS` clause; it then represents the conjunction of itself and the constraint_expression in that `:HAS` clause.

### Name specifications

name_specification ::= name_alternative { name_alternative_separator name_alternative }  
name_alternative_separator ::= `,` | `|`  

## Commands

command ::= `@` | `%` | delete_command | copy_command | `|` | `#` | `*` | `&`  
delete_command ::= `-` | `!`  
copy_command ::= `+` | `$` 