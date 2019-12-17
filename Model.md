# New Collections

Users create a new collection by naming it. The name is checked against existing annotations. If there are no objects with `forCollection` keys or annotations with `forCollection` in the `body` discovered, the name is "good". If there is already one, offer the user a chance to create one that is suggested. The new collection name is passed to the URL and to the `<meta collectionPage="THIS_PAGE">` element in the header.

# New Items

Users add items to the current collection by creating an annotation that adds `forCollection` to it. This item is identified in a variety of ways:

1. **Reference**—provide a link to the resource somewhere on the Internet. This must be a resolvable URI that provides a document (JSON, maybe XML or others in the future) for including in the collection. These items will be processed for any existing properties and then decorated with any additional annotations within the ecosystem and rendered.
1. **Import**—start a new item, but begin with some referenced object. The user can redact or add other decorations and the result will be completely imported into RERUM.
1. **Identify**—create a completely new item. In Eventities, it must be evidenced-based identity so some sort of citation must occur to initialize a "new" item.
    * *Digital Link* is useful when there is some HTML page or on-line debris of some sort, but no accessible and encoded object;
    * *Citation* creates an object anchored to an academic citation, as in print references. The citation does not need to represent the resource itself, as if a book or article, but the evidence that the object being created exists, as a footnote supports an assertion or references an original concept or theory.
    * *Assertion* applies only to the creator's reputation for its existence. In most cases, this would only be a placeholder until better evidence is attached. Even when the object is the creator's own original concept or composition, it would still be most likely to reference it as it has been previously published elsewhere.

# Item Decoration

Although some external items will be very well described in their own context, there are several types of additional information someone may wish to assert:
1. **Description**—the type of information that is often called `metadata` in other environments serves to describe the resource, typically within a defined schema. In this application, the authority of these descriptions rests on the evidence, so controversy and ambiguity is not unexpected.
1. **Encoding**—sometimes there already exists an authoritative assertion or annotation that needs to be converted into another vocabulary. For example, a catalog record may record a `title` as `Omnis Liber` and it may be useful to create a `dc:title` record that calls itself out as `dc:language : "la"` as well. This would be very common for properties like "date" that have many different machine readable formats that mean mostly the same thing, but may be useful to different external tools.
1. **Commentary**—longer form descriptions, contextual statements, disclaimers, or other related contributions (even multimedia) may not be considered part of a catalog entry or description, but is important to include.
1. **Relationship**—placing this resource into a relationship with another resource (especially within a collection) is a powerful annotation, but not one that is always useful in the normal item detail visualization.
1. **Metadata**—information about the format of the resource itself, in its digital form, should be distinct from the descriptions of the represented item.

Each of these properties/annotations/references must have at least some information around them. In addition to a `key` of some sort (preferably a fixed vocabulary) and a value with a human label for it is important. The evidence for each assertion is also useful, though the structure for this is still not clearly defined.