## Interface
The **User** should be able to see their own **Collection**s to "load" one into the workspace. This should definitely be locally stored with an ability to force an update. The Collections themselves do not exist in RERUM, but the name is used by entities that belong within it. RCM will look for Annotations that look like:

```json
{
  "creator": "http://store.rerum.io/v1/id/USER_AGENT"
  "target": "http://store.rerum.io/v1/id/abc123",
  "body": { "forCollection": {"value": "COLLECTION_NAME"} },
  "__rerum.generatedBy": "http://store.rerum.io/v1/id/RCM_AGENT"
} 
```

The list of distinct `body.forCollection` values is the names of the Collections that were created or annotated by the **User**.