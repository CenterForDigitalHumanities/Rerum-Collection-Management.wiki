It should be simple to have a browsers for Public **Collections** and/or Public **Things** because the publication of them is managed through Rerum Inbox or another LDN service. Whenever an individual object is [released](https://github.com/CenterForDigitalHumanities/rerum_server/blob/master/API.md#rerum-released) in RCM, it becomes available for query. Further, for "Publication" a User can [formally announce](http://inbox-docs.rerum.io) their Collection to an LDN service—the `object` will be the [[RCM serializer|Serializers]] for the published Collection.

## Releasing a **Collection**
A named Collection, once it has anything in it, can be released by the Creator User. This will take the form of an assertion of the `Motivation: "releasing"` targeting the [[RCM serializer|Serializers]] for the Collection. The User should be able to see a preview of the Collection as it is before committing. Each Thing and annotation does not need to be individually released—RCM will filter for the date of release to provide a consistent experience. Depending on the interface, non-owner Users may be able to visualize changes between releases as well. Released Collections become available to other RCM Users or applications querying an RCM service.

## Publishing a **Collection**
A named Collection, having been released, may also be announced to Rerum Inbox or another LDN. This is a big deal and needs to be clearly User-driven. It will only be offered to the Creator User and only on released Collections. The LDN service is external to RCM and supports completely independent pages accessing the information. It is likely that RCM's unauthenticated web space will include a list of "Published Collections" and post announcements about them.

## Releasing a **Thing**
Once a **User** has created a [[Thing]] and annotated it to their satisfaction, it may be published outside of any Collection. There should not be an interface to create a Thing without an owning Collection (or this is not Rerum Collection Management) but there is a possibility that some other application is creating Things in a common model. The release of a Thing does not have a direct impact on their use within RCM, but makes them available to the [[Public Things Browser]] and may be used as a filter in other applications. The serializer will work as with Collections, using the released date as a threshold. Perhaps an interface helper here would allow a User to release all their annotations about a Thing at the same time, locking it down at a moment.

## Publishing a **Thing**
There is no interface or use case for announcing a Thing to an external service.

## Interface Notes
A list of Things may be retrieved similar to the Collections, above, and viewed in and out of context. Within RCM, we will count on a few visual helpers:

1. **Iconography**: Icons will be inset on any thumbnails, showing what sort of object it is. At the highest level, Thing or Collection, but types of Stacks, commonly-used types for Things, or hints from file formats may be used to make the icon more precise.
1. **Thumbnails**: In many cases, a thumbnail or cover image of the object will be available and a large version of the Icon will be available if not. Users will regularly see the "card" view of their objects and be motivated to personalize these.
1. **Names**: All objects will have at least one `name` label that will be used to display "titles" when included in a list.
1. **Descriptions**: Short descriptions or blurbs will be available for many types of objects and may be generated for common types that do not easily accommodate a blurb.
1. **Viewer**: Every card will have a clear link to the in-app viewer for Things or Collections. This is the same link that can be shared out with others and uses the serializer to generate its content.
