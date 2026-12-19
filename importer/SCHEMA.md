# Message Vault JSON schema (version 1)

```json
{
  "schemaVersion": 1,
  "conversation": {
    "title": "optional",
    "participants": [],
    "type": "individual",
    "identifier": null
  },
  "exportedAt": "ISO-8601 or null",
  "coverage": {
    "complete": false,
    "checkedAgainstSource": false,
    "expectedCount": null,
    "hasMore": null,
    "notes": []
  },
  "messages": [{
    "id": null,
    "timestamp": "ISO-8601 or null",
    "sender": null,
    "senderAddress": null,
    "direction": "incoming | outgoing | unknown",
    "text": "original body",
    "edited": null,
    "reactions": [],
    "attachments": []
  }]
}
```

Unknown values must be null or omitted. Keep duplicate records. Message Vault sorts valid timestamps chronologically but does not deduplicate. Attachment entries should describe only metadata actually supplied; set contentAvailable true only when bytes were actually exported.
