<a id="classes"></a>
# 3.1 Classes

<a id="celestialobject"></a>
## Celestial object

*Class*

**IRI:** `https://example.org/sky#CelestialObject`

A naturally occurring object in space.

|  |  |
|---|---|
| CURIE | `sky:CelestialObject` |
| Subclasses | [Star](classes.md#star) |
| Used in | in range of [Observed object](object-properties.md#observedobject) |

<a id="observation"></a>
## Observation

*Class*

**IRI:** `https://example.org/sky#Observation`

A record of a celestial object seen at a particular time.

|  |  |
|---|---|
| CURIE | `sky:Observation` |
| Used in | in domain of [Made with](object-properties.md#madewith), [Observation time](datatype-properties.md#observedat), [Observed object](object-properties.md#observedobject) |

<a id="star"></a>
## Star

*Class*

**IRI:** `https://example.org/sky#Star`

A luminous body of plasma held together by its own gravity.

|  |  |
|---|---|
| CURIE | `sky:Star` |
| Superclasses | [Celestial object](classes.md#celestialobject) |
| Instances | [Sirius](individuals.md#sirius) |

<a id="telescope"></a>
## Telescope

*Class*

**IRI:** `https://example.org/sky#Telescope`

An instrument used to observe distant objects.

|  |  |
|---|---|
| CURIE | `sky:Telescope` |
| Used in | in range of [Made with](object-properties.md#madewith) |
