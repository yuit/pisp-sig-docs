<!--
Data Type Documentation Template
Guidelines:
- Preserve original specification text, cardinalities, constraints, and type links; do not invent example payloads or extra fields.
- List value types first, followed by object types, within a single Data Types section.
- Keep a compact metadata strip directly under each type heading.
- Use `1`, `0..1`, `1..n`, `0..n` for cardinalities and bold field names.
- Omit optional subsections (Constraints / Format, Conditional Rules, Examples, Notes) when not present in the specification.
-->

# <Data Types Title>

> <Brief overview of the data types covered in this document and their relationship to [Ref. 1](./references.md).>

## At a Glance

| Type | Base Type | Origin | Summary |
| --- | --- | --- | --- |
| [<ElementTypeName>](#elementtypename) | <e.g. String(1..1023)> | New *(or Extends Ref. 1 §<x.y.z>)* | <One-line description.> |
| [<ObjectTypeName>](#objecttypename) | Object | New *(or Extends Ref. 1 §<x.y.z>)* | <One-line description.> |

---

## Data Types

<!-- List value types first -->

### <ElementTypeName>

| Base Type | Origin |
| --- | --- |
| <e.g. String(1..1023)> | New *(or Extends [Ref. 1](./references.md) §<x.y.z>)* |

<Original specification description of the element type.>

**Constraints / Format** *(omit if none)*
- <Length, allowed character set, or conditional format rules from the spec.>

```text
<Regex pattern, if specified>
```

**Examples** *(omit unless included in the original specification)*
```json
{
  "<field>": "<original spec example>"
}
```

> **Note:** <Preserve any normative callout from the original specification. Omit if none.>

---

<!-- Follow with object types -->

### <ObjectTypeName>

| Kind | Origin |
| --- | --- |
| **Object** | New *(or Extends [Ref. 1](./references.md) §<x.y.z>)* |

<Original specification description of the object.>

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **<fieldName>** | <1 \| 0..1 \| 1..n \| 0..n> | [<Type>](#anchor) | <Original field description.> |

**Conditional / Polymorphic Rules** *(omit if none)*
- If **<discriminatorField>** is `<VALUE_A>`, **<fieldName>** has type [<TypeA>](#anchor).
- If **<discriminatorField>** is `<VALUE_B>`, **<fieldName>** has type [<TypeB>](#anchor).

---

## Reused Types (FSPIOP Ref. 1)

*(Omit if none)*

The following types are used without modification from [Ref. 1](./references.md).

| Type | FSPIOP Ref. 1 Section | Notes |
| --- | --- | --- |
| **<TypeName>** | Section <x.y.z> | <Optional note.> |
