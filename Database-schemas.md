# Notification object

Represents a single Spyglass notification.

## Object structure

| Name               | Type        | Description                                                                                |
|--------------------|-------------|--------------------------------------------------------------------------------------------|
| _id                | binary      | Binary document ID. See below for additional details.                                      |
| channel            | string      | Discord text channel that this notification posts to.                                      |
| created_at         | date        | Timestamp of when the notification was created.                                            |
| created_by         | string      | ID of the Discord user that created the notification.                                      |
| embed_color        | string      | HEX string representing the embed accent color.                                            |
| embed_flags        | int         | Customization flags for this notification. See below.                                      |
| error_count?       | int         | The amount of times this notification failed to send.                                      |
| guild              | string      | Discord guild ID that this notification belongs to.                                        |
| image_url          | string?     | Custom embed image URL.                                                                    |
| last_event?        | LastEvent   | Object representing details of the most recent post. See below.                            |
| message            | string      | Message template to be used when sending a notification.                                   |
| regex?             | Regex       | Object representing details about Regular Expression filtering. See below.                 |
| regex_mode?        | int?        | Logical filtering for regex. `0` for OR, `1` for AND.                                      |
| stream_end_action  | int?        | Action for stream offline events. See below.                                               |
| stream_end_message | string?     | Message template to be used when sending an 'offline' notification.                        |
| streamer_id        | string      | ID of the Twitch streamer.                                                                 |
| streamer_name      | string      | Login username of the Twitch streamer.                                                     |
| updated_at         | date        | Timestamp of when this notification was most recently updated, or the time it was created. |

### Document ID considerations

The document must have a custom `_id` field to properly track notification deletion. This custom `_id` should have a binary value with the first 8 bytes being the streamer ID encoded as big endian, and the following 12 bytes being a normally generated `ObjectId` value's binary representation. To do this in Python 3:

```py
oid_bytes = ObjectId().binary
streamer_id_bytes = streamer_id_int.to_bytes(8, byteorder="big")
doc_binary_id = Binary(streamer_id_bytes + oid_bytes)
```

### `embed_flags` values

| Field    | Name                | Description                                                                                                                                                           |
|----------|---------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `1 >> 0` | minimal_embed       | Remove the stream preview from the embed. Overriden by `no_embed`.                                                                                                    |
| `1 >> 1` | no_embed            | Remove the message embed entirely.                                                                                                                                    |
| `1 >> 2` | extended_cooldown   | Deprecated. Add an 8-hour cooldown between notification posts. Not implemented in v1.0.1 of spyglass-receiver.                                                        |
| `1 >> 3` | embed_image_box_art | Replace the embed's stream preview with an image of the current game's box art.                                                                                       |
| `1 >> 4` | auto_crosspost      | Automatically [crosspost](https://discord.com/developers/docs/resources/channel#crosspost-message) the notification message if it belongs to an announcement channel. |

### LastEvent object

| Name                    | Type    | Description                                                          |
|-------------------------|---------|----------------------------------------------------------------------|
| at                      | date    | Timestamp of when the event occurred.                                |
| error                   | Error?  | Details about an error, if one happened.                             |
| message_id              | string? | Snowflake ID of the message that was sent, if any.                   |
| notified_stream_offline | bool    | True if the most recent event was for a stream offline notification. |
| regex_matched           | bool    | True if the notification event matched any/all regex patterns set.   |
| stream_id               | string  | Twitch stream ID.                                                    |

#### Error object

| Name    | Type   | Description                 |
|---------|--------|-----------------------------|
| code    | int    | Discord API error code.     |
| message | string | Discord API error message.  |
| status  | int    | HTTP status of the request. |

### Regex object

| Name     | Type          | Description                                    |
|----------|---------------|------------------------------------------------|
| mode     | int           | `0` for logical OR, `1` for logical AND.       |
| patterns | list[Pattern] | List of pattern objects for this notification. |

#### Pattern object

| Name       | Type   | Description                                                                        |
|------------|--------|------------------------------------------------------------------------------------|
| field      | string | One of `game`, `title`.                                                            |
| match_type | bool   | True if the pattern must match to send a notification, false if it must not match. |
| pattern    | string | Regular Expression pattern.                                                        |

### `stream_end_action` values

| Value | Name       | Description                                               |
|-------|------------|-----------------------------------------------------------|
| 0     | do_nothing | Do nothing. Default.                                      |
| 1     | send_new   | Send a new message when the stream goes offline.          |
| 2     | edit       | Edit the existing 'stream online' notification message.   |
| 3     | delete     | Delete the existing 'stream online' notification message. |