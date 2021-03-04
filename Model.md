# Concepts

### Things

A Thing is any singular record, such as an image, book, or concept that is collected in this tool. Things can appear in the same collection more than once and may be described in different ways. As seen below, a Thing must be able to be conceptualized, but does not need to be real, precise, or tangible.

### Stacks

Stacks are special Things that are called such for human ease. The root of everything represented within an instance of this tool is a single Stack, which appears in one of these shapes:

1. **List** is the most specific option, where order matters and there is a discrete object in storage that defines everything in the Stack. This is probably cumbersome for entire exhibits, but may be useful for internal collections. This List is not editable outside the tool itself.
1. **Set** is as limited as List, but does not impose order. In a frequently shifting collection, this may be a good default location for new items, for example.
1. **Collection** is a dynamic and open way of aggregating Things. Instead of a central directory of contents, the Collection is granted an identifier and it is annotated onto any number of resources as `forCollection`. In this way, any data source queried for annotations may provide new entries that the original author did not. Some rules may be set for accepting items (show only moderated items, resources collected through my annotations, resources created within this tool, etc.). Because the contents are unpredictable, sorting is possible, but not strict ordering.

Because Stacks are Things that become relevant as soon as they serve to contain any Thing else, they are useful within collections for the types of records that are considered "compound objects" in other tools. A book, for example, may contain many pages, each with some unique description, but appear in the complete exhibit as a single item with top-level description for sorting, searching, and identifying.

### References

Annotations are the technical mycelia that connect all the records within a collection to its description, commentary, and relationships. At the end of these various pointers may be a reference to an external object of some type. Even if this reference is fragile, it is useful for several cases within an exhibit.

1. **Content** is the digital resource itself and whatever it may be surrogate for. If I am creating a collection of manuscripts from Lyons in the 10th century, the reference to the IIIF Manifest offered by the BNF provides digital authority and much of the content and description for the record.
1. **Description** adds to an existing record by attaching properties (externally defined key-value pairs) or creating new ones and relying on an external source for the content (such as a video, published text, image) or a fragment selector of the same.
1. **Evidence** is the most frequent use of references in a well-constructed collection. Each Thing should have evidence that it exists and the assertions about its description should be equally supported. Most of this evidence is cited from external sources. Evidence is the vaguest in form, since it may be almost any format and often requires a human intervention to comprehend, but the most ubiquitous.

### Interfaces

The collections and records each have browser-based locations to interact with them. Permissions for objects in RERUM are always open, so the interfaces are where constraints are applied, filters are imposed, and authentication is asserted.

#### Minimum Viable Product

* Start a collection
* Edit a collection
* Add a Thing
* Edit a Thing
* Public Thing browser
* Public Thing detail view

#### Completeness Includes

* Manage a group of contributors
* Apply templates for details based on type
* Rendering referenced resources
* Data endpoints for Things
* TinyThings rollup for quick redeployment

#### Completeness with Gravy-Sauce

* Visualizations (timeline, map, network)
* Navigation alternatives
* Thing detail modules for specific properties/data types
* 3rd party link-outs (View in Universal Viewer, open in Rerum Playground)

# New Collections

Users create a new collection by naming it. The name is checked against existing annotations. If there are no objects with `forCollection` keys or annotations with `forCollection` in the `body` discovered, the name is "good". If there is already one, offer the user a chance to create one that is suggested. The new collection name is passed to the URL and to the `<meta collectionPage="THIS_PAGE">` element in the header.

# New Things

Users add Things to the current collection by creating an annotation that adds `forCollection` to it. This Thing is identified in a variety of ways:

1. **Reference**: provide a link to the resource somewhere on the Internet. This must be a resolvable URI that provides a document (JSON, maybe XML or others in the future) for including in the collection. These Things will be processed for any existing properties and then decorated with any additional annotations within the ecosystem and rendered.
1. **Import**: start a new Thing, but begin with some referenced object. The user can redact or add other decorations and the result will be completely imported into RERUM.
1. **Identify**: create a completely new Thing. In Eventities, it must be evidenced-based identity so some sort of citation must occur to initialize a "new" Thing.
    * *Digital Link* is useful when there is some HTML page or on-line debris of some sort, but no accessible and encoded object;
    * *Citation* creates an object anchored to an academic citation, as in print references. The citation does not need to represent the resource itself, as if a book or article, but the evidence that the object being created exists, as a footnote supports an assertion or references an original concept or theory.
    * *Assertion* applies only to the creator's reputation for its existence. In most cases, this would only be a placeholder until better evidence is attached. Even when the object is the creator's own original concept or composition, it would still be most likely to reference it as it has been previously published elsewhere.

# Thing Decoration

Although some external Things will be very well described in their own context, there are several types of additional information someone may wish to assert:
1. **Description**: the type of information that is often called `metadata` in other environments serves to describe the resource, typically within a defined schema. In this application, the authority of these descriptions rests on the evidence, so controversy and ambiguity is not unexpected.
1. **Encoding**: sometimes there already exists an authoritative assertion or annotation that needs to be converted into another vocabulary. For example, a catalog record may record a `title` as `Omnis Liber` and it may be useful to create a `dc:title` record that calls itself out as `dc:language : "la"` as well. This would be very common for properties like "date" that have many different machine readable formats that mean mostly the same, but may be useful to different external tools.
1. **Commentary**: longer form descriptions, contextual statements, disclaimers, or other related contributions (even multimedia) may not be considered part of a catalog entry or description, but is important to include.
1. **Relationship**: placing this resource into a relationship with another resource (especially within a collection) is a powerful annotation, but not one that is always useful in the normal Thing detail visualization.
1. **Metadata**: information about the format of the resource itself, in its digital form, should be distinct from the descriptions of the represented Thing.

Each of these properties/annotations/references must have at least some information around them. In addition to a `key` of some sort (preferably a fixed vocabulary) and a value with a human label for it is important. The evidence for each assertion is also useful, though the structure for this is still not clearly defined.