In this document, sets of characters are described in the UnicodeSet notation defined in the [“Unicode Sets” section](https://www.unicode.org/reports/tr35/#Unicode_Sets) of Unicode Technical Specification #35, _Unicode Locale Data Markup Language_.

All references to _The Unicode Standard_ are to version TODO(egg): figure out which version KSP uses.

Words in bold in the syntax are matched using the case-insensitive comparison of the .NET invariant culture.

> **Example:** `:Firﬆ` matches `:` **first**.

> **Ramification:** case-insensitive comparison according to .NET’s invariant culture is not equivalent to caseless matching as defined in definition D144 of _The Unicode Standard_: Neither `:Firſt` nor `:Firﬅ` match `:` **first**. See the [“Casing” section](https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-6.0#casing) in the .NET documentation for the String class.



# ConfigNode

A character is a code point which is not in [`[:General_Category=Surrogate:]`](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AGeneral_Category%3DSurrogate%3A%5D&g=&i=).

> **Note:** this is distinct from a C# `char`, which is a UTF-16 code unit.

> **Ramification:** Under this definition, a [noncharacter code point](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3ANoncharacter_code_Point%3A%5D&g=&i=) is a character.

> **To be honest:** KSP can read configuration files with unpaired surrogates, and `ConfigNode` objects can be directly constructed with unpaired surrogates. However, KSP saves configuration files in UTF-8, so such configurations cannot be saved.

The game database consists of the texts of one or more configuration_files.

The text of a configuration_file is a sequence of separate lexical elements. Each lexical element is formed from a sequence of characters, and is either a line_terminator, a delimiter, an identifier, a string, or a comment.

A space is a character in [`[[:White_Space:]-[\r\n]]`](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%5B%3AWhite_Space%3A%5D-%5B%5Cr%5Cn%5D%5D&g=&i=).

One or more spaces are allowed between any two adjacent lexical elements, or before the first of a configuration file.

A _line_terminator_ is either a LINE FEED, a CARRIAGE RETURN, the sequence (CARRIAGE RETURN, LINE FEED), or the end of the file.

A _delimiter_ is any of the following characters: `{` `}` `=`.

An _identifier_ is a nonempty sequence of characters neither starting nor ending with a space which contains none of `{`, `}`, `=`, `//`, nor a line_terminator.

A _string_ is a sequence of characters neither starting nor ending with a space which contains none of `{`, `}`, `//`, nor a line_terminator.

> **Note:** A string may be empty.

A _comment_ is a sequence of characters starting with `//` and extending to the next line_terminator.

## Syntax

configuration_file ::= { _top_level_\_node | end_of_line }  
configuration ::= { node | value | end_of_line }  
node ::= [_node_\_identifier] { end_of_line } `{` configuration `}`  
value ::= [_value_\_identifier] `=` string  
end_of_line ::= [comment] line_terminator  


> **To be honest:** A configuration_file can also contain unpaired right curly brackets and top-level values. A configuration or configuration_file can also contain *dangling identifiers*,  that is, identifiers that are neither part of a node nor a value.
>
> Unpaired right curly brackets, top-level values, and dangling identifiers have no effect on the meaning of a configuration file.
>
> Nodes can be terminated by the end of the file instead of `}`.  Such nodes behave as if the appropriate `}` were inserted at the end of the file.
>
> These anomalies can be incorporated into the grammar as follows:
> 
> end_of_line_sequence ::= end_of_line { end_of_line }  
> dangling_identifier_sequence ::= _dangling_\_identifier end_of_line_sequence { _dangling_\_identifier end_of_line_sequence }  
> configuration_file ::= { _top_level_\_node | end_of_line | _top_level_\_value | _dangling_\_`}` } [ dangling_identifier_sequence | incomplete_node ]  
> configuration ::= { node | value | end_of_line }  [ dangling_identifier_sequence ]  
> node ::= [ [ dangling_identifier_sequence ] _node_\_identifier] { end_of_line } `{` configuration `}`  
> incomplete_node ::= [ [ dangling_identifier_sequence ] _node_\_identifier] { end_of_line } `{` incomplete_configuration  
> incomplete_configuration ::= { node | value | end_of_line } [ dangling_identifier_sequence | incomplete_node ]  
> value ::= [ [ dangling_identifier_sequence ] _value_\_identifier] `=` string  

> **Ramification:** Any sequence of characters is a valid configuration_file.

## Semantics

Comments have no effect on the meaning of a configuration file.

# ModuleManager

In the presence of ModuleManager, a node can be _ill-formed_.

An ill-formed node has no effect on the game database, and causes ModuleManager to emit an error message.

A top-level node is ill-formed unless its _node_\_identifier is either an insert_node_identifier or a patch_identifier:

insert_node_identifier ::= primary_tag { `:` needs_tag }  
patch_identifier ::= command primary_tag [ `[` name_specification `]` ] { `:` qualifying_tag }  
name_specification ::= name_alternative { name_alternative_separator name_alternative }  
name_alternative_separator ::= ',' | '|'  
qualifying_tag  ::= pass_specifier | needs_tag | has_tag  
needs_tag ::= **needs** `[` _mod_\_tag_value `]`  
has_tag ::= **has** `[` condition `]`  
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

If the patch_identifier of a patch contains more than one pass specifier, only the first one is taken into account; [a warning is emitted](https://github.com/sarbian/ModuleManager/blob/838677db5f2d2c17c1ce653489a3caa974110009/ModuleManager/Patches/ProtoPatchBuilder.cs#L111-L224).

If the patch_identifier of a patch contains more than one **needs** tag, only the first one is taken into account; [a warning is emitted](https://github.com/sarbian/ModuleManager/blob/838677db5f2d2c17c1ce653489a3caa974110009/ModuleManager/Patches/ProtoPatchBuilder.cs#L111-L224).

If the patch_identifier of a patch contains more than one **has** tag, only the first one is taken into account; [a warning is emitted](https://github.com/sarbian/ModuleManager/blob/838677db5f2d2c17c1ce653489a3caa974110009/ModuleManager/Patches/ProtoPatchBuilder.cs#L84).

A patch is ill-formed unless it is an edit patch, a delete patch, or a copy patch.

An _edit patch_ is a patch whose command is `@`.

An edit patch whose configuration contains a node with the _node_\_identifier `MM_PATCH_LOOP` is a _loop patch_.

A _delete patch_ is a patch whose command is a delete_command.

The configuration of a delete patch has no effect on the game database.

A _copy patch_ is a patch whose command is a copy_command.

In the tag_sequence of the _node_\_identifier of a patch, if there is more than one **needs** tag, only the first one is taken into account; [a warning is emitted](https://github.com/sarbian/ModuleManager/blob/838677db5f2d2c17c1ce653489a3caa974110009/ModuleManager/Patches/ProtoPatchBuilder.cs#L62).

> **Note:** In the absence of unrecogized _qualifying_\_tags, redundant **needs** tags, redundant colons, redundant square brackets, redundant pass specifiers, and _trailer_\_tag_parts, and up to the order of the **has** tag, **needs** tag, and pass specifier,
> 
> patch_node_identifier ::= patch_command _primary_\_tag [ `[` tag_value `]` ] [ `:` **has** `[` tag_value `]` ] [ `:` pass_specifier ] [ `:` **needs** `[` tag_value `]` ]  
> pass_specifier ::= **first** | **before** `[` tag_value `]` | **for** `[` tag_value `]` | **after** `[` tag_value `]` | **last** `[` tag_value `]` | **final**  
> patch_command ::= `@` | `-` | `!` | `+` | `$`

## Commands

command ::= `@` | `%` | delete_command | copy_command | `|` | `#` | `*` | `&`  
delete_command ::= `-` | `!`  
copy_command ::= `+` | `$`  

## Tag sequences

A tag_part is a sequence of identifier characters that does not contain the characters `[`, `]`, nor `:`.

A tag_value is a sequence of identifier characters wherein square brackets are matched:

tag_value ::= { tag_part | `:` | `[` tag_value `]` tag_value }

tag ::= _key_\_tag_part [ `[` tag_value `]` [ _trailer_\_tag_part ] ]  
tag_sequence ::= _primary_\_tag { `:` {`:`} } _qualifying_\_tag } {`:`}

Trailing `:` at the end of a tag_sequence are ignored; [a warning is emitted](https://github.com/sarbian/ModuleManager/blob/838677db5f2d2c17c1ce653489a3caa974110009/ModuleManagerTests/Tags/TagListParserTest.cs#L167-L169).

Extraneous `:` within a tag_sequence are ignored; [a warning is emitted](https://github.com/sarbian/ModuleManager/blob/838677db5f2d2c17c1ce653489a3caa974110009/ModuleManagerTests/Tags/TagListParserTest.cs#L235-L237).

If present, the tag_value of the _primary_\_tag of a tag_sequence is the _name specifier_ of that tag_sequence.

A _qualifying_\_tag whose _key_\_tag_part matches any of the following is _defined_:

**needs**, **has**, **first**, **before**, **for**, **after**, **last**, **final**

Any other _qualifying_\_tag  is *unrecognized*. Unrecogized _qualifying_\_tags are ignored; [a warning is emitted](https://github.com/sarbian/ModuleManager/blob/838677db5f2d2c17c1ce653489a3caa974110009/ModuleManager/Patches/ProtoPatchBuilder.cs#L232).

A defined tag is referred to by its _key_\_tag_part.

> **Example:** in the tag_sequence `principia_initial_state:NEEDS[RealSolarSystem]`, the _qualifying_\_tag `NEEDS[RealSolarSystem]` is a **needs** tag.

The following tags are _pass specifiers_: **first**, **before**, **for**, **after**, **last**, **final**.

The following tags are _parameterless_: **first**, **final**.  All other defined tags are _parameterized_.

A tag_value on a parameterless tag is ignored. A warning is emitted: [**first**](https://github.com/sarbian/ModuleManager/blob/838677db5f2d2c17c1ce653489a3caa974110009/ModuleManager/Patches/ProtoPatchBuilder.cs#L100), [**final**](https://github.com/sarbian/ModuleManager/blob/838677db5f2d2c17c1ce653489a3caa974110009/ModuleManager/Patches/ProtoPatchBuilder.cs#L213).

A tag sequence is valid if any parameterized tag has a nonempty tag_value.