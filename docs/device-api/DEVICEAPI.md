# Device API Specification

**Version:** 0.0.0 (in development)

# 1. Overview

## 1.1 Purpose

This protocol defines the communication interface between a desktop daemon (client) and an edge
device (e.g., wireless headphones, smart speaker, audio receiver). The protocol enables:

1. Device discovery on the local network
1. Session negotiation and parameter configuration
1. Remote control and status monitoring
1. High-quality audio streaming

## 1.2 Scope

The protocol covers four distinct phases of communication:

1. Discovery — Locating available edge devices on the network
1. Handshake — Negotiating audio parameters and establishing communication channels
1. Command Exchange — Sending control commands and receiving responses
1. Audio Streaming — Transmitting real-time audio data via RTP

## 1.3 Conventions

**Data Types**

All protocol structures are defined using C-style data types from `<stdint.h>`.
Implementations in other languages SHOULD use equivalent fixed-size types:

| C Type     | Size (bytes) | Description                                 |
| :--------- | :----------- | :------------------------------------------ |
| `uint8_t`  | 1            | Unsigned 8-bit integer                      |
| `uint16_t` | 2            | Unsigned 16-bit integer                     |
| `uint32_t` | 4            | Unsigned 32-bit integer                     |
| `char`     | N            | N Fixed-size ASCII string (null-terminated) |

**Byte Order**

All multi-byte fields (`uint16_t`, `uint32_t`) are transmitted in big-endian (network byte order),
including RTP fields. Implementations MUST convert to/from host byte order using `htonl`/`htons`
when sending and `ntohl`/`ntohs` when receiving (or the `*_pack` / `*_unpack` helpers from
`device-protocol.h`).

**Structure Alignment**

All protocol structures are packed to ensure no padding bytes are inserted between fields. In
`device-protocol.h` this is done via the `PROTOCOL_PACKED` macro: `__attribute__((packed))` on
GCC/Clang and a `#pragma pack(push, 1)` region on MSVC. Compile-time size checks
(`PROTOCOL_STATIC_ASSERT`) guard the wire layout.

**Reserved Fields**

Fields marked as reserved MUST be set to zero by the sender and SHOULD be ignored by the receiver.
These fields are reserved for future protocol extensions.

**Magic Number**

All non-RTP packets MUST begin with the magic number `0xDEADBEEF` to validate packet integrity and
identify protocol packets.

# 2. Common Header

## 2.1. Constants (Macros)

| Constant (Macro) | Value        | Description                                       |
| :--------------- | :----------- | :------------------------------------------------ |
| `PROTOCOL_MAGIC` | `0xDEADBEEF` | Needed to validate the correctness of the package |
| `PROTOCOL_VERSION` | `0x0000` | Protocol version (0.0, in development) |

## 2.2. Protocol header

All protocol packets (except RTP) share a common header structure that provides basic validation and
extensibility.

| Field     | Type       | Size | Description                                          |
| :-------- | :--------- | :--- | :--------------------------------------------------- |
| `magic`   | `uint32_t` | 4    | MUST be PROTOCOL_MAGIC (0xDEADBEEF)                  |
| `version` | `uint16_t` | 2    | Protocol version (e.g., 0x0100 for v1.0)             |
| `length`  | `uint16_t` | 2    | Total packet length in bytes (including this header) |

```c
/**
 * @brief Universal header for all protocol packets (except RTP)
 *
 * This header MUST be the first field of every protocol structure.
 * It ensures extensibility and provides basic validation.
 */
typedef struct {
    uint32_t magic;                 /**< Must be PROTOCOL_MAGIC (0xDEADBEEF) */
    uint16_t version;               /**< Protocol version */
    uint16_t length;                /**< Total packet length in bytes (including this header) */
} PROTOCOL_PACKED protocol_header_t;
```

## 2.3. Discovery phase

The Discovery phase allows a desktop daemon to locate available edge devices on the local network.
The daemon broadcasts a discovery request, and all compatible devices respond with their
identification and handshake port information.

**Transport:** UDP (broadcast/multicast)

**Port:** Configurable (typically in the range 60000-60010)

**Direction:** Daemon → Device (request), Device → Client (response)

The request SHOULD be sent as a UDP broadcast to the network broadcast address (e.g.,
`192.168.0.255/24`) or to a configured multicast group. The daemon SHOULD listen on the same port
for responses.

### Discovery Request (`discovery_request_t`)

The desktop daemon broadcasts this packet to discover all available edge devices on the network.

| Field      | Type                | Size | Description                                   |
| :--------- | :------------------ | :--- | :-------------------------------------------- |
| `header`   | `protocol_header_t` | 8    | Protocol header (magic, version, length)      |
| `reserved` | `uint8_t[16]`       | 16   | Reserved for future use (MUST be zero-filled) |

**Total Size:** 24 bytes

```c
/**
 * @brief Discovery request - broadcast by daemon to find devices
 *
 * Sent as UDP broadcast. All fields after the header are reserved for future use.
 */
typedef struct {
    protocol_header_t header;       /**< length = sizeof(discovery_request_t) */
    uint8_t reserved[16];           /**< Reserved for future extensions (zero-filled) */
} PROTOCOL_PACKED discovery_request_t;
```

### Discovery Response (`discovery_response_t`)

An edge device sends this response to announce its presence and capabilities after receiving a valid
discovery request.

| Field            | Type                | Size | Description                                                 |
| :--------------- | :------------------ | :--- | :---------------------------------------------------------- |
| `header`         | `protocol_header_t` | 8    | Protocol header (magic, version, length)                    |
| `name`           | `char[64]`          | 64   | Human-readable device name (null-terminated ASCII)          |
| `mac`            | `uint8_t[6]`        | 6    | Device MAC address (binary format)                          |
| `ip`             | `uint8_t[16]`       | 16   | IPv4 or IPv6 address in binary format (network byte order)  |
| `flags`          | `uint8_t`           | 1    | Bit 0 (`DISCOVERY_RESPONSE_IS_IPV6`) = IPv6 address         |
| `handshake_port` | `uint16_t`          | 2    | TCP port for the handshake phase                            |
| `reserved`       | `uint8_t[31]`       | 31   | Reserved for future use (MUST be zero-filled)               |

**Total Size:** 128 bytes

**Response Behavior**

Upon receiving a discovery request, the device SHOULD:

1. Validate the request header (magic, length, version)
1. Prepare a response with its current configuration
1. Send the response to the source address and port of the request
1. NOT respond if the request is malformed or invalid

**IP Address Handling**

- IPv4 addresses are stored in bytes 0-3 of the `ip` field, with the remaining bytes set to zero
- IPv6 addresses use all 16 bytes of the `ip` field
- The `DISCOVERY_RESPONSE_IS_IPV6` bit (bit 0) of the `flags` field determines how to interpret
  the `ip` field

```c
/**
 * @brief Discovery response - sent by device to advertise its capabilities
 */
typedef struct {
    protocol_header_t header;       /**< length = sizeof(discovery_response_t) */

    /* Device identification */
    char name[64];                  /**< Human-readable device name (null-terminated) */
    uint8_t mac[6];                 /**< Device MAC address */
    uint8_t ip[16];                 /**< IPv4 or IPv6 address (binary format) */
    uint8_t flags;                  /**< see `discovery_response_flags_t` */
    uint16_t handshake_port;        /**< TCP port for handshake phase */

    uint8_t reserved[31];           /**< Reserved for future extensions (zero-filled) */
} PROTOCOL_PACKED discovery_response_t;
```

## 2.4. Handshake Phase

The Handshake phase establishes a session between the desktop daemon and the edge device. The daemon
connects via TCP, negotiates audio parameters, and receives the actual port assignments for command
exchange and RTP audio streaming.

**Transport:** TCP

**Port:** Received in `discovery_response_t::handshake_port`

**Direction:** Daemon → Device (phase 1), Device → Daemon (phase 2), Daemon → Device (phase 3)

### Handshake Request (`handshake_phase1_t`)

The desktop daemon initiates the handshake to request a session with the edge device and negotiate
audio parameters. Sent from host to device.

| Field    | Type                | Size | Description                                   |
| :------- | :------------------ | :--- | :-------------------------------------------- |
| header   | `protocol_header_t` | 8    | Protocol header (magic, version, length)      |
| reserved | `uint8_t[16]`       | 16   | Reserved for future use (MUST be zero-filled) |

**Total size:** 24 bytes

```c
/**
 * @brief Handshake request - client negotiates session parameters
 */
typedef struct {
    protocol_header_t header;       /**< length = sizeof(handshake_phase1_t) */
    uint8_t reserved[16];           /**< Reserved for future extensions (zero-filled) */
} PROTOCOL_PACKED handshake_phase1_t;
```

**Connection Behavior**

The daemon SHOULD:

1. Establish a TCP connection to device_ip:handshake_port
1. Send the handshake request (phase 1) immediately after connection
1. Wait for the handshake response (phase 2)
1. Send the handshake acceptance (phase 3)
1. Close the connection after the exchange (or handle error)

**Timeout Handling**

1. TCP connection timeout: 3 seconds
1. Response timeout: 5 seconds
1. On timeout: close connection and retry with exponential backoff

### Handshake Response (`handshake_phase2_t`)

The edge device responds with the negotiated audio parameters and port assignments for command and
RTP communication. Sent from device to host.

| Field                   | Type                | Size | Description                                         |
| :---------------------- | :------------------ | :--- | :-------------------------------------------------- |
| `header`                | `protocol_header_t` | 8    | Protocol header (magic, version, length)            |
| `network.rtp_port`      | `uint16_t`          | 2    | UDP port for receiving RTP audio stream             |
| `network.commands_port` | `uint16_t`          | 2    | TCP port for command exchange                       |
| `network.reserved`      | `uint8_t[4]`        | 4    | Reserved for future use (MUST be zero-filled)       |
| `audio.sample_rate`     | `uint16_t`          | 2    | Audio sample rate in Hz (e.g., 44100, 48000, 96000) |
| `audio.channels`        | `uint8_t`           | 1    | Number of audio channels (1=mono, 2=stereo, 4=quad) |
| `audio.bit_width`       | `uint8_t`           | 1    | Bits per sample (16, 24, or 32)                     |
| `audio.reserved`        | `uint8_t[4]`        | 4    | Reserved for future use (MUST be zero-filled)       |
| `reserved`              | `uint8_t[16]`       | 16   | Reserved for future use (MUST be zero-filled)       |

**Total Size:** 40 bytes

**Parameter Negotiation**

Currently, the protocol uses server-driven negotiation, meaning:

1. The device determines the audio parameters (sample rate, channels, bit width)
1. The client MUST use the parameters provided in the response
1. Future versions may add client-side negotiation via the reserved fields

**Post-Handshake Actions**

After receiving the handshake response, the client MUST:

1. Validate the negotiated audio parameters and decide whether it can use them
1. Send the handshake acceptance (`handshake_phase3_t`) with the appropriate flags
1. Open UDP socket on rtp_port to receive audio
1. Establish TCP connection to commands_port for command exchange
1. Store audio parameters for decoding RTP payloads
1. Maintain both connections for the duration of the session

```c
/**
 * @brief Handshake response - device assigns ports and confirms session
 */
typedef struct {
    protocol_header_t header;       /**< length = sizeof(handshake_phase2_t) */

    /* Assigned ports */
    struct {
        uint16_t rtp_port;          /**< UDP port for RTP audio stream */
        uint16_t commands_port;     /**< TCP port for command exchange */
        uint8_t reserved[4];        /**< Padding */
    } network;

    /* Negotiated audio parameters */
    struct {
        uint16_t sample_rate;       /**< Audio sample rate in Hz (e.g. 44100, 48000) */
        uint8_t channels;           /**< Audio channel count (1, 2, 4) */
        uint8_t bit_width;          /**< Audio bit depth (16, 24, 32) */
        uint8_t reserved[4];        /**< Padding */
    } audio;

    uint8_t reserved[16];           /**< Reserved for future extensions (zero-filled) */
} PROTOCOL_PACKED handshake_phase2_t;
```

### Handshake Acceptance (`handshake_phase3_t`)

The host confirms that it accepted the device parameters. Sent from host to device.

| Field      | Type                | Size | Description                                                  |
| :--------- | :------------------ | :--- | :----------------------------------------------------------- |
| `header`   | `protocol_header_t` | 8    | Protocol header (magic, version, length)                     |
| `flags`    | `uint8_t`           | 1    | Bit 0: `HANDSHAKE_PHASE3_READY`; bit 1: `HANDSHAKE_PHASE3_UNSUPPORTED_AUDIO` |
| `reserved` | `uint8_t[15]`       | 15   | Reserved for future use (MUST be zero-filled)                |

**Total Size:** 24 bytes

```c
typedef enum {
    HANDSHAKE_PHASE3_READY = (1 << 0),
    HANDSHAKE_PHASE3_UNSUPPORTED_AUDIO = (1 << 1),
} handshake_phase3_flags_t;

/**
 * @brief Handshake response accepted.
 * From Host to Device.
 */
typedef struct {
    protocol_header_t header;       /**< length = sizeof(handshake_phase3_t) */
    uint8_t flags;                  /**< see `handshake_phase3_flags_t` */
    uint8_t reserved[15];           /**< Reserved for future extensions (zero-filled) */
} PROTOCOL_PACKED handshake_phase3_t;
```

## 2.5. Command Exchange

The Command Exchange phase provides bidirectional control between the desktop daemon (host) and the
edge device. Unlike earlier revisions, both sides can initiate messages: the host sends commands and
events to the device, and the device sends commands (for example, triggered by physical buttons) and
events to the host.

**Transport:** TCP

**Port:** Received in handshake_phase2_t::network.commands_port

**Direction:** Bidirectional — Daemon → Device and Device → Daemon

**Connection:** A single persistent, full-duplex TCP connection is used for the entire session. Both
sides MUST be able to read and write concurrently. Outgoing frames MUST be serialized (one complete
frame per write) so that frames from different tasks/handlers are never interleaved.

### Packet Types (`command_packet_type_t`)

| Type                     | Value  | Sender        | Expected answer                                     |
| :----------------------- | :----- | :------------ | :-------------------------------------------------- |
| `COMMAND_PACKET_REQUEST` | `0x00` | Either side   | `RESPONSE` with final status and result payload     |
| `COMMAND_PACKET_RESPONSE` | `0x01` | Either side   | None                                                |
| `COMMAND_PACKET_EVENT`   | `0x02` | Either side   | `RESPONSE` with `CMD_ACCEPTED` and an empty payload |

- **REQUEST** is used when the result of an operation matters (e.g. `CMD_PLAY_PAUSE`,
  `CMD_HOST_VOLUME_SET`, `CMD_BATTERY_GET`).
- **EVENT** is a notification. The receiver validates it, enqueues it for processing, and answers
  with a `RESPONSE` carrying `status = CMD_ACCEPTED` and an all-zero payload. `CMD_ACCEPTED` only
  means the event was accepted for processing; it is not a completion report and carries no
  information. If the event is unknown or malformed, the receiver answers with
  `CMD_ERROR_UNKNOWN` or `CMD_INVALID` instead.
- **RESPONSE** echoes `command`, `sequence` and `timestamp` of the original REQUEST or EVENT.

### Sequence Numbers

Each side maintains its own independent monotonic 16-bit sequence counter for outgoing REQUEST and
EVENT packets:

1. The sender increments its counter for each new REQUEST or EVENT
1. The receiver echoes the `sequence` in the RESPONSE
1. This allows each sender to match responses with its own outstanding requests/events
1. Sequence numbers start at 0 and wrap around from 65535 to 0
1. A sequence number MUST NOT be reused while its RESPONSE is still pending
1. The two directions have independent sequence spaces — the same sequence number MAY be pending
   simultaneously in both directions

### Timestamps

Every REQUEST and EVENT includes a timestamp field:

1. The sender sets it to the current time in milliseconds since the Unix epoch
1. The receiver echoes the timestamp in the RESPONSE
1. Useful for latency measurement and debugging

### Command and Event IDs (`command_id_t`)

Commands are valid only in the listed direction. A command received in the wrong direction MUST be
answered with `CMD_ERROR_UNKNOWN`.

#### Host → Device (REQUESTS)

| Command                | Value  | Description                                      | Request payload        | Response payload               |
| :--------------------- | :----- | :----------------------------------------------- | :--------------------- | :----------------------------- |
| `CMD_NOP`              | `0x00` | No operation (test connectivity)                 | none                   | none                           |
| `CMD_PING`             | `0x01` | Ping request (expects `CMD_OK`)                  | none                   | none                           |
| `CMD_DISCONNECT`       | `0x02` | Gracefully terminate the session                 | none                   | none                           |
| `CMD_GET_STATUS`       | `0x03` | Request full device status                       | none                   | `raw` (implementation-defined) |
| `CMD_RESTART`          | `0x04` | Restart the device                               | none                   | none                           |
| `CMD_VOLUME_SET`       | `0x20` | Set **device** volume                            | `volume_level` (0-100) | `volume_level` (applied value) |
| `CMD_VOLUME_GET`       | `0x21` | Get **device** volume                            | none                   | `volume_level` (0-100)         |
| `CMD_BATTERY_GET`      | `0x40` | Get battery level                                | none                   | `battery_level` (0-100)        |
| `CMD_FIRMWARE_VERSION` | `0x41` | Get firmware API version                         | none                   | `version` (big-endian uint16)  |

`CMD_NOP` and `CMD_PING` MAY also be sent by the device and are answered in the same way.

#### Device → Host (REQUESTS, e.g. buttons)

| Command                | Value  | Description                                 | Request payload        | Response payload               |
| :--------------------- | :----- | :------------------------------------------ | :--------------------- | :----------------------------- |
| `CMD_HOST_VOLUME_SET`  | `0x22` | Set **host** (system) volume                | `volume_level` (0-100) | `volume_level` (applied value) |
| `CMD_HOST_VOLUME_GET`  | `0x23` | Get **host** (system) volume                | none                   | `volume_level` (0-100)         |
| `CMD_PLAY`             | `0x60` | Start or resume host playback               | none                   | none                           |
| `CMD_PAUSE`            | `0x61` | Pause host playback                         | none                   | none                           |
| `CMD_PLAY_PAUSE`       | `0x62` | Toggle host playback                        | none                   | none                           |
| `CMD_NEXT_TRACK`       | `0x63` | Skip to the next track                      | none                   | none                           |
| `CMD_PREVIOUS_TRACK`   | `0x64` | Skip to the previous track                  | none                   | none                           |
| `CMD_STOP`             | `0x65` | Stop host playback                          | none                   | none                           |

**Device buttons:** buttons SHOULD send semantic commands as REQUEST packets. For example, a
play/pause button sends `CMD_PLAY_PAUSE` and receives the final status. Volume buttons track the
cached host volume (updated by responses to `CMD_HOST_VOLUME_SET`/`CMD_HOST_VOLUME_GET` and by
`EVT_HOST_VOLUME_CHANGED`) and send `CMD_HOST_VOLUME_SET` with the clamped target level.

#### Events (`COMMAND_PACKET_EVENT`)

| Event                          | Value  | Direction     | Payload                                          |
| :----------------------------- | :----- | :------------ | :----------------------------------------------- |
| `EVT_HOST_VOLUME_CHANGED`      | `0x80` | Host → Device | `volume_level` (0-100)                           |
| `EVT_PLAYBACK_STATE_CHANGED`   | `0x81` | Host → Device | `playback_state` (0=stopped, 1=playing, 2=paused) |
| `EVT_BATTERY_CHANGED`          | `0x82` | Device → Host | `battery_level` (0-100)                          |
| `EVT_CHARGING_CHANGED`         | `0x83` | Device → Host | `charging` (0 = not charging, 1 = charging)      |
| `EVT_DEVICE_VOLUME_CHANGED`    | `0x84` | Device → Host | `volume_level` (0-100)                           |

Every EVENT is acknowledged by the receiver with a `RESPONSE` packet whose `status` is
`CMD_ACCEPTED`, whose `command`, `sequence` and `timestamp` echo the event, and whose `payload` is
all zeros.

```c
/**
 * @brief Command packet types
 */
typedef enum {
    COMMAND_PACKET_REQUEST  = 0x00, /**< Command request; expects RESPONSE with result */
    COMMAND_PACKET_RESPONSE = 0x01, /**< Response to a REQUEST or EVENT */
    COMMAND_PACKET_EVENT    = 0x02, /**< Notification; expects RESPONSE with CMD_ACCEPTED */
} command_packet_type_t;

/**
 * @brief Command and event IDs
 */
typedef enum {
    /* System commands */
    CMD_NOP = 0x00,
    CMD_PING = 0x01,
    CMD_DISCONNECT = 0x02,
    CMD_GET_STATUS = 0x03,
    CMD_RESTART = 0x04,

    /* Device audio control (Host->Device) */
    CMD_VOLUME_SET = 0x20,
    CMD_VOLUME_GET = 0x21,

    /* Host audio control (Device->Host) */
    CMD_HOST_VOLUME_SET = 0x22,
    CMD_HOST_VOLUME_GET = 0x23,

    /* Device info (Host->Device) */
    CMD_BATTERY_GET = 0x40,
    CMD_FIRMWARE_VERSION = 0x41,

    /* Media transport (Device->Host) */
    CMD_PLAY = 0x60,
    CMD_PAUSE = 0x61,
    CMD_PLAY_PAUSE = 0x62,
    CMD_NEXT_TRACK = 0x63,
    CMD_PREVIOUS_TRACK = 0x64,
    CMD_STOP = 0x65,

    /* Events */
    EVT_HOST_VOLUME_CHANGED = 0x80,
    EVT_PLAYBACK_STATE_CHANGED = 0x81,
    EVT_BATTERY_CHANGED = 0x82,
    EVT_CHARGING_CHANGED = 0x83,
    EVT_DEVICE_VOLUME_CHANGED = 0x84,
} command_id_t;

typedef enum {
    PLAYBACK_STATE_STOPPED = 0,
    PLAYBACK_STATE_PLAYING = 1,
    PLAYBACK_STATE_PAUSED  = 2,
} playback_state_t;
```

### Response Codes (`command_response_type_t`)

| Code                | Value  | Description                                             |
| :------------------ | :----- | :------------------------------------------------------ |
| `CMD_OK`            | `0x00` | Request executed successfully                            |
| `CMD_ERROR_UNKNOWN` | `0x01` | Unknown/unsupported command or command in wrong direction |
| `CMD_INVALID`       | `0x02` | Invalid parameters                                       |
| `CMD_ACCEPTED`      | `0x03` | EVENT accepted for processing (no result payload)        |

```c
/**
 * @brief Response codes (command_packet_t::status for RESPONSE packets)
 */
typedef enum {
    CMD_OK = 0x00,
    CMD_ERROR_UNKNOWN = 0x01,
    CMD_INVALID = 0x02,
    CMD_ACCEPTED = 0x03,
} command_response_type_t;
```

### Command Packet (`command_packet_t`)

| Field       | Type                | Size | Description                                                   |
| :---------- | :------------------ | :--- | :------------------------------------------------------------ |
| `header`    | `protocol_header_t` | 8    | Protocol header (magic, version, length)                      |
| `timestamp` | `uint32_t`          | 4    | Sender timestamp in milliseconds since epoch (Unix time)      |
| `sequence`  | `uint16_t`          | 2    | Per-sender monotonic sequence number                          |
| `type`      | `uint8_t`           | 1    | Packet type (`command_packet_type_t`)                         |
| `command`   | `uint8_t`           | 1    | Command/event ID (`command_id_t`)                             |
| `status`    | `uint8_t`           | 1    | Response code (`command_response_type_t`); 0 unless RESPONSE  |
| `flags`     | `uint8_t`           | 1    | Reserved (MUST be 0)                                          |
| `payload`   | `union`             | 64   | Command-specific payload (see below)                          |
| `reserved`  | `uint8_t[14]`       | 14   | Reserved for future use (MUST be zero-filled)                 |

**Total size:** 96 bytes

Payload union members:

| Member           | Type       | Size | Used by                                                                 |
| :--------------- | :--------- | :--- | :---------------------------------------------------------------------- |
| `volume_level`   | `uint8_t`  | 1    | `CMD_VOLUME_SET/GET`, `CMD_HOST_VOLUME_SET/GET`, `EVT_*_VOLUME_CHANGED` |
| `battery_level`  | `uint8_t`  | 1    | `CMD_BATTERY_GET`, `EVT_BATTERY_CHANGED`                                |
| `playback_state` | `uint8_t`  | 1    | `EVT_PLAYBACK_STATE_CHANGED`                                            |
| `charging`       | `uint8_t`  | 1    | `EVT_CHARGING_CHANGED`                                                  |
| `version`        | `uint16_t` | 2    | `CMD_FIRMWARE_VERSION` (convert with `command_packet_t_payload_version_*`) |
| `raw`            | `uint8_t[64]` | 64 | Future commands and `CMD_GET_STATUS`                                 |

```c
/**
 * @brief Generic command/response/event packet
 */
typedef struct {
    protocol_header_t header;       /**< length = sizeof(command_packet_t) */
    uint32_t timestamp;             /**< Sender timestamp (ms since epoch) */
    uint16_t sequence;              /**< Per-sender monotonic sequence number */
    uint8_t  type;                  /**< command_packet_type_t */
    uint8_t  command;               /**< command_id_t */
    uint8_t  status;                /**< command_response_type_t, 0 unless RESPONSE */
    uint8_t  flags;                 /**< Reserved (MUST be 0) */

    union {
        uint8_t  volume_level;
        uint8_t  battery_level;
        uint8_t  playback_state;
        uint8_t  charging;
        uint16_t version;

        uint8_t  raw[64];
    } payload;

    uint8_t reserved[14];           /**< Reserved for future extensions (zero-filled) */
} PROTOCOL_PACKED command_packet_t;
```

### Framing, Timeouts and Reconnect

1. On receive, read the 8-byte `protocol_header_t`, validate `magic`, `version` and that `length`
   equals `sizeof(command_packet_t)` (reject and close the connection on malformed frames), then
   read the remaining bytes until a full frame is received
1. Implementations SHOULD apply a response timeout (e.g. 2-5 seconds) to pending REQUEST/EVENT
   entries
1. Only idempotent commands MAY be retried automatically (`CMD_PING`, `CMD_*_GET`, and absolute
   `CMD_*_VOLUME_SET`). Toggle/relative commands such as `CMD_PLAY_PAUSE`, `CMD_NEXT_TRACK` and
   `CMD_PREVIOUS_TRACK` MUST NOT be retried automatically
1. On disconnect, clear pending entries and resynchronize state after reconnect (`CMD_GET_STATUS`,
   `CMD_BATTERY_GET`, `CMD_HOST_VOLUME_GET`, plus `EVT_*` updates)
1. If no command connection exists, the device cannot send host-directed commands; buttons SHOULD be
   handled locally or ignored, depending on their function

## 2.6. Audio streaming

Audio is transmitted from the edge device to the desktop daemon using the Real-time Transport
Protocol (RTP) as defined in RFC 3550. RTP provides:

1. Sequencing — Detecting packet loss and reordering
1. Timing — Synchronizing audio playback
1. Payload identification — Supporting different audio codecs

**Transport:** UDP

**Port:** Received in handshake_phase2_t::network.rtp_port

**Direction:** Device → Daemon (one-way streaming)

| Field     | Type       | Size | Description                                                                            |
| :-------- | :--------- | :--- | :------------------------------------------------------------------------------------- |
| `ver_p_x_cc` | `uint8_t`  | 1    | Byte 0: V (bits 6-7, MUST be 2) \| P (bit 5, 0) \| X (bit 4, 0) \| CC (bits 0-3, MUST be 0) |
| `m_pt`    | `uint8_t`  | 1    | Byte 1: M (bit 7, marker on last packet of a frame) \| PT (bits 0-6, 96-127 for dynamic) |
| `sequence`  | `uint16_t` | 2    | Incrementing sequence number. Starts at a random value and increments by 1 per packet.  |
| `timestamp` | `uint32_t` | 4    | RTP timestamp. Increments based on sample rate.                                          |
| `ssrc`      | `uint32_t` | 4    | Synchronization source identifier. Unique per audio stream.                             |

Bit fields are represented as plain bytes (instead of implementation-defined C bitfields) to
guarantee a well-defined layout. Use the inline helpers from `device-protocol.h`
(`rtp_get_version`/`rtp_set_version`, `rtp_get_padding`, `rtp_get_extension`, `rtp_get_cc`,
`rtp_get_marker`/`rtp_set_marker`, `rtp_get_payload_type`/`rtp_set_payload_type`) or the `RTP_*_MASK`
masks. The multi-byte fields are transmitted in network byte order (big-endian).

```c
/**
 * @brief RTP header for audio streaming
 *
 * Complies with RFC 3550. Payload follows immediately after the header.
 */
typedef struct {
    uint8_t  ver_p_x_cc;   /**< (ver << 6) | (p << 5) | (x << 4) | cc */
    uint8_t  m_pt;         /**< (m << 7) | pt */
    uint16_t sequence;     /**< Incrementing sequence number */
    uint32_t timestamp;    /**< RTP timestamp */
    uint32_t ssrc;         /**< Synchronization source ID (unique per stream) */
} PROTOCOL_PACKED rtp_header_t;
```

**Sequence Number Handling**

The client SHOULD:

1. Track the expected sequence number
1. Detect and handle out-of-order packets
1. Detect packet loss (missing sequence numbers)
1. Use the sequence number for jitter buffer management

**Timestamp Handling**

The RTP timestamp increments based on the sample rate: `timestamp_increment = (samples_per_frame)`

For example, with 48kHz sample rate and 10ms frames:
`timestamp_increment = 48000 * 0.010 = 480 samples`

**SSRC (Synchronization Source)**

The SSRC:

1. Uniquely identifies the audio stream
1. Is randomly generated by the device at session start
1. Remains constant for the duration of the session
1. Allows multiple audio sources to be mixed

Since the device will support one audio source, this field can be ignored.

**Audio format specification**

The audio format is specified during the handshake phase:

| Parameter  | Description                                                    |
| :--------- | :------------------------------------------------------------- |
| Encoding   | Raw PCM (no compression)                                       |
| Sample     | Rate As specified in `handshake_phase2_t::audio.sample_rate` |
| Channels   | As specified in `handshake_phase2_t::audio.channels`         |
| Bit Width  | As specified in `handshake_phase2_t::audio.bit_width`        |
| Endianness | Little-endian                                                  |

### RTP Packet Size Calculation

The total RTP packet size consists of the fixed header and the variable payload:

```
packet_size = sizeof(rtp_header_t) + payload_size
packet_size = 12 + payload_size
```

The payload size depends on the audio parameters negotiated during handshake. Audio is typically
transmitted in fixed-duration frames:

```
payload_size = (sample_rate × frame_duration_ms × channels × bit_width) / (1000 × 8)
packet_size = sizeof(rtp_header_t) + (sample_rate × frame_duration_ms × channels × bit_width) / (1000 × 8)
```

Where:

- `sample_rate` — Number of audio samples per second (in Hz)
- `channels` — Number of audio channels (1, 2, or 4)
- `bit_width` — Bits per sample (16, 24, or 32)
- `frame_duration_ms` — Frame duration in milliseconds, we will use `frame_duration_ms=10`

Example: 44.1 kHz, Stereo, 16-bit

```
payload_size = (44100 × 10 × 2 × 16) / 8000 = 14112000 / 8000 = 1764 bytes
packet_size = 12 + 1764 = 1776 bytes
```

# Header example

Use [device-protocol.h](./device-protocol.h) header file as reference.
