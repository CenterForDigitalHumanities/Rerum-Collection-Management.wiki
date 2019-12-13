# New Collections

Users create a new collection by naming it. The name is checked against existing annotations. If there are no objects with `forCollection` keys or annotations with `forCollection` in the `body` discovered, the name is "good". If there is already one, offer the user a chance to create one that is suggested. The new collection name is passed to the URL and to the `<meta collectionPage="THIS_PAGE">` element in the header.

# New Items

Users add items to the current collection by creating an annotation that adds `forCollection` to it. This item is identified in a variety of ways:

1. **Reference**—provide a link to the resource somewhere on the Internet. This must be a resolvable URI that provides a document (JSON, maybe XML or others in the future) for including in the collection. These items will be processed for any existing properties and then decorated with any additional annotations within the ecosystem and rendered.
1. **Import**—start a new item, but begin with some referenced object. The user can redact or add other decorations and the result will be completely imported into RERUM.
1. **Identify**—