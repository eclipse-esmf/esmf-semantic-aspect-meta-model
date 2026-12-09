---
status: proposed
---
# Multiple example values per Property

## Context and Problem Statement

SAMM currently allows at most one `samm:exampleValue` per Property. Authors may need several
examples to explain what a Property accepts and where its validation rules draw the line.

* An IP address Property that accepts both IPv4 and IPv6 can show a valid address from each family,
  such as `192.0.2.10` and `2001:db8::10`.
* A battery charge Property constrained to an inclusive range of 0 to 100 percent can show valid
  values at both boundaries and within the range, such as `0`, `50`, and `100`.
* An author can document `192.0.2.256` as a counterexample to show that an IPv4 octet above 255 is
  rejected.

How should SAMM support multiple valid examples per Property while preserving example behavior for
existing Aspect Models? [GitHub issue #381](https://github.com/eclipse-esmf/esmf-semantic-aspect-meta-model/issues/381)

## Decision Drivers

* Support multiple valid examples per Property and apply the relevant datatype and Characteristic
  checks to each value.
* Define how generators select one example for a single-valued field, including fields within
  Entities, and how they use multiple values in collection examples.
* Preserve the validity and generated example payloads of existing Aspect Models.
* Prefer approaches that let older SDK versions validate models with multiple examples and generate
  a usable example payload.
* Keep the modeling syntax simple for authors and reuse existing validation rules where possible.
* Prefer an approach that allows SAMM and SDK changes to be adopted in stages.

## Considered Options

* **Make `samm:exampleValue` repeatable.** Allow multiple values and let each tool decide how to use
  them.
* **Make `samm:exampleValue` repeatable with generation rules.** Sort examples by lexical form, use
  the first value for single-valued fields, and use all values in that order for collections.
* **Keep a primary example and add further examples.** Keep `samm:exampleValue` as the primary
  example and introduce repeatable `samm:additionalExampleValue`. Additional values require a
  primary example.
* **Use an ordered list of examples.** Introduce `samm:exampleValues` as a nonempty RDF list that
  authors can use in place of `samm:exampleValue`. The first list entry serves as the primary example.

## Decision Outcome

The proposed option is **Keep a primary example and add further examples**. A Property may declare
at most one `samm:exampleValue` as its primary example and zero or more
`samm:additionalExampleValue` values. Declaring any additional value requires a primary example.

Apply the relevant datatype and Characteristic checks to additional values. The existing
`StructuredValue` construction check continues to use the primary example.

Generators use the primary example for single-valued fields, including fields within Entity
examples. With the proposed SDK support, collection examples can also include the additional values.
In a generated List, the primary value appears first.

This gives authors control over the primary example and preserves the existing `samm:exampleValue`
contract, so tools can adopt support for additional values in stages.

### Examples

#### Scalar Property

An IP address Property can document both IPv4 and IPv6 values. The additional example records a
valid IPv6 address, and the generated payload uses the IPv4 address selected as the primary example.

```turtle
:ipAddress a samm:Property ;
   samm:characteristic :IpAddressCharacteristic ;
   samm:exampleValue "192.0.2.10" ;
   samm:additionalExampleValue "2001:db8::10" .
```

The payload is the same before and after adding the IPv6 example.

```json
{
  "ipAddress": "192.0.2.10"
}
```

#### Entity

An Entity example is assembled from its Properties. Authors can choose primary values for `street`
and `city` that form a coherent address.

```turtle
:address a samm:Property ;
   samm:characteristic :AddressCharacteristic .

:AddressCharacteristic a samm-c:SingleEntity ;
   samm:dataType :Address .

:Address a samm:Entity ;
   samm:properties ( :street :city ) .

:street a samm:Property ;
   samm:characteristic samm-c:Text ;
   samm:exampleValue "Main Street 1" ;
   samm:additionalExampleValue "Hauptstraße 5" .

:city a samm:Property ;
   samm:characteristic samm-c:Text ;
   samm:exampleValue "Berlin" ;
   samm:additionalExampleValue "Tbilisi" .
```

The primary values produce the same payload before and after adding the alternatives.

```json
{
  "address": {
    "street": "Main Street 1",
    "city": "Berlin"
  }
}
```

#### List

A List of product IDs currently gets one element from its primary example. With the proposed SDK
change, it can include the additional values as further elements.

```turtle
:productIds a samm:Property ;
   samm:characteristic :IdList ;
   samm:exampleValue "urn:mycompany.com:product-id:401765"^^xsd:anyURI ;
   samm:additionalExampleValue "urn:mycompany.com:product-id:982211"^^xsd:anyURI .

:IdList a samm-c:List ;
   samm:dataType xsd:anyURI .
```

The proposed SDK would generate this payload.

```json
{
  "productIds": [
    "urn:mycompany.com:product-id:401765",
    "urn:mycompany.com:product-id:982211"
  ]
}
```

### Consequences

* Good, because the proposal adds an optional attribute in SAMM `2.3.0`. Existing Aspect Models
  remain valid and produce the same example payloads without migration.
* Good, because `getExampleValue()` continues to return the primary example. Older SDKs that can
  read the model can still generate a payload from that value, and support for additional examples
  can follow in stages.
* Bad, because authors need to learn when to use each of the two example attributes, and SAMM takes
  on another vocabulary term to maintain.
* Bad, because validation must cover additional values and enforce that they have a corresponding
  primary example.
* Bad, because the generator determines the order of additional elements in a List example. Authors
  can select the first element through the primary example.

## Validation

Exploratory checks used `samm-cli 2.16.2` with models in the SAMM `2.1.0` or `2.2.0` namespaces.
The CLI validated models containing the proposed `samm:additionalExampleValue` attribute and
generated payloads using the primary `samm:exampleValue`. The collection check used a Set of strings.

The implementation should satisfy these checks.

* SHACL accepts several valid additional examples when a primary example is present. It rejects a
  second primary example or any additional example declared without a primary.
* Additional values that fail applicable datatype or Characteristic checks are rejected. The
  existing `StructuredValue` construction check still uses the primary example.
* Existing Aspect Models produce the same payloads. When additional examples are present,
  single-valued fields, including fields within Entities, use their primary examples.
* With the updated SDK, a generated List starts with the primary value and includes the additional
  values.

## Pros and Cons of the Options

### Make `samm:exampleValue` repeatable

* Good, because authors can use the existing attribute for multiple examples, with a smaller change
  to the specification and shapes.
* Bad, because tools can choose different values for the same single-valued field. Older SHACL
  shapes reject a second `samm:exampleValue`.

### Make `samm:exampleValue` repeatable with generation rules

* Good, because a shared rule gives generators a predictable way to select one value or populate a
  collection using the existing attribute.
* Bad, because lexical sorting determines the primary value and List order. In an Entity, sorting
  each Property independently can combine values the author intended for different examples.
* Bad, because this approach inherits the validation limitation of the repeatable attribute and
  requires SDK support for the generation rules.

### Keep a primary example and add further examples

* Good, because authors explicitly choose the primary value for each Property. Tools that can read
  the model can continue to use that value through `samm:exampleValue`.
* Bad, because SAMM gains a second attribute and must validate the additional values and their
  dependency on the primary example. The generator determines the order of additional List elements.

### Use an ordered list of examples

* Good, because authors choose the full order of examples, with the primary value first.
* Bad, because the shapes must validate the list and its members and enforce that each Property uses
  one example form. The SDK also needs to read the new list.
* Bad, because the SDK used in the exploratory checks generated fallback values when the examples
  were supplied only through the list.

## Outlook

* **SAMM.** Add `samm:additionalExampleValue` to the `2.3.0` vocabulary. Extend the Property and
  Characteristic shapes to validate additional values and require a primary example. Update the
  specification, examples, and shape tests.
  [Vocabulary](../../esmf-semantic-aspect-meta-model/src/main/resources/samm/meta-model/2.3.0/aspect-meta-model-definitions.ttl#L157) ·
  [Property shapes](../../esmf-semantic-aspect-meta-model/src/main/resources/samm/meta-model/2.3.0/aspect-meta-model-shapes.ttl#L298) ·
  [Characteristic shapes](../../esmf-semantic-aspect-meta-model/src/main/resources/samm/characteristic/2.3.0/characteristic-shapes.ttl#L433)
* **SDK.** Extend the Java Property API, model loader, and builder to carry additional examples.
  Update JSON and Parquet generators to include them in collections, and update documentation
  generators to display them. Define the order generators use for additional List elements.
