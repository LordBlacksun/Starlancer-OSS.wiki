# Networking & Save Formats

All [verified] by reading the decompilation and the disassembly, except where marked **[inferred]**
or **[open]**. Names in `snake_case` (`game_save`, `mission_number`, `net_session` and the like) are
[OpenReliant](https://github.com/vdmkenny/openreliant)'s, from its `ghidra/names/LANCER.EXE.tsv`,
used here with credit; `update_pilots` is ours, from the function's own assertion. The
`DPIMESSAGE_*` and `DPGMESSAGE_*` names are the game's own.

## Multiplayer — DirectPlay

| Addr | Role |
|---|---|
| `0x004B5C50` | **DPInit** — `CoCreateInstance(DirectPlay)` + address object; provider switch `DAT_005DB8D8`: `0` = TCP/IP, `1` = IPX, `2` = modem, `3` = serial (baud table 9600…256000), each loading the stock DirectPlay service-provider GUID (`0x4DCE58`, `0x4DCE68`, `0x4DCE38`, `0x4DCE48`). This row said `0` = IPX, `2` = TCP/IP, `3` = modem/serial until 2026-09-29. |
| `0x004B6A80` | **DPSYS handler** — message `dwType` `0x03`/`0x05`/`0x21`/`0x31`/`0x101`/`0x103`/`0x109` = create / destroy / delete player, SESSION-LOST, HOST, SET-NAME, CHAT. Player tables `DAT_005DB8F0` (stride `0xFC`) and `DAT_005DB650` (stride `0x3C`); 0x20-byte names. |
| `0x004B51D0` | DPERR (`0x8877xxxx`) → string decoder. |
| `0x004BC390` | **DirectPlay capability check** (`GetCaps`): reads the async and group-optimized flags, and sets the multicast switch `0x005DB648`. The `"The game requires Winsock 2.0"` lines are only advice it prints when `DPCAPS_ASYNCSUPPORTED` is clear. This row said "Winsock-2.0 capability check" until 2026-09-29. |
| `0x004B9670` | **Receive pump**: `GetMessageCount`, then `Receive` into `0x005DCCE8` (the sender's DPID at `0x005DCCEC`), growing the buffer on `DPERR_BUFFERTOOSMALL`. Messages from DPID 0 go to the DPSYS handler, the rest to `0x004B6F80`. See [Packets](#packets). |
| `0x004B6F80` | **Game-message dispatcher**: reads a 7-bit id at a time and jumps through the table at `0x004B9514`, logging each message by its name from `0x0050CA94`. |
| `0x004B6E50`, `0x004B9830` | **Bit reader** and **bit writer**. See [The bit stream](#the-bit-stream). |
| `0x004B9920`, `0x004B99B0` | **Game messages**: start one in a slot's buffers; end and send every buffer. See [Sending](#sending). |
| `0x004B9B40`, `0x004B9B80` | **Session messages**: start one; end it and send it at once, guaranteed. |
| `0x004BCD40`, `0x004BCD10` | **Send**: `IDirectPlay4::Send` (`+0x68`) from the local DPID `0x005DC5F8`; `0x004BCD40` also adds the bytes to `0x005DB8DC`. |
| `0x004B9F60` | **Chat**: `SendChatMessage` (`+0xA0`), guaranteed; it arrives as `DPSYS_CHAT`. |
| `0x004BC720`, `0x004BC9A0` | **Join** and **leave** a session. See [Session set-up](#session-set-up). |

Source modules: `lancer\game\DPBits.cpp`, `DPSession.cpp`, `deathmatch.cpp`, `DPReceivePackets.cpp`
(string at `0x0050DE64`) and `DPSendPackets.cpp` (`0x0050DF48`). Lobby support targets
the MSN Gaming Zone ("started by the zone").

OpenReliant's source map (`src/engine/sources.zig`, from link order) places `DPBits.cpp` at
`0x004B5740` to `0x004B66C6`, `DPReceivePackets.cpp` at `0x004B6F80` to `0x004B97F3`,
`DPSendPackets.cpp` at `0x004B9F60` to `0x004BAAB3` and `DPSession.cpp` at `0x004BCA00` to
`0x004BCBD2`. The DPSYS handler `0x004B6A80` and the bit reader `0x004B6E50` lie between the first
two and inside neither, so which file holds them is **[open]**.

### The bit stream

Messages are bit-packed, least significant bit first.

- **Reading.** `0x004B6E50` (`__fastcall`: the destination in ECX, the number of bits in EDX)
  copies that many bits out of the receive buffer `0x005DCCE8` from the bit cursor `0x005DCC9C`,
  advances the cursor and returns 1. Off a byte boundary each output byte is
  `(next_byte & low_mask[shift]) << (8 - shift) | (this_byte & high_mask[shift]) >> shift`, with the
  mask tables at `0x0050CA7C` (`FF FE FC F8 F0 E0 C0 80 00`) and `0x0050CA88`
  (`00 01 03 07 0F 1F 3F 7F FF`); the last, partial byte is masked to the bits asked for.
  `0x004B6F20` (the number of bits in ECX; returns the value) and `0x004B6F40` are thin wrappers.
- **Writing.** `0x004B9830` (the source in ECX, the number of bits in EDX) appends to the current
  buffer (`[0x005DCD1C]`, its bit cursor at `*[0x005DD528]`) in the same order, masking the last
  byte with `0x0050CA88`. It writes nothing and returns 0 when there is no buffer or when the write
  would take the buffer to `0x4000` bits or more (`0x004B9857`).

### Packets

A packet (one DirectPlay message) is a run of the game's messages, each a 7-bit id followed by its
fields; id 0, `DPMESSAGE_END`, ends the run.

- The pump `0x004B9670` gives every message from DPID 0 (DirectPlay's own system messages) to the
  DPSYS handler `0x004B6A80`, and the rest to the dispatcher `0x004B6F80`.
- The dispatcher reads an id (`0x004B6F9A`), logs `%d Receiving %s` (`0x0050DEEC`) with the id's
  name from the table at `0x0050CA94`, and jumps through the table at `0x004B9514`; each handler
  reads its fields and goes back for the next id. An id above `0x4F` logs
  `Bad DPMessage number %d` and fails an assertion (`0x004B94E4`).
- While `mission_loaded` (`0x00588734`) is clear, an id from `0x1C` to `0x4F` ends the packet as
  id 0 does (`0x004B6FB0` to `0x004B6FCA`): the game's messages are dropped outside a mission.
- The ids fall in two ranges: `0x01` to `0x1B` are the session's (`DPIMESSAGE_*`), `0x1C` to `0x4F`
  the game's (`DPGMESSAGE_*`). The name table holds 80 names, `DPMESSAGE_END` first.

### Sending

The two ranges go out in two ways.

- **Session messages go one to a packet.** `0x004B9B40` (the id in ECX) starts one in a buffer of
  its own (`0x005DCD24`, its bit count at `0x005DD530`) and writes the id; `0x004B9B80` (a DPID in
  ECX, 0 for every player) writes the END and sends it at once with `DPSEND_GUARANTEED`.
- **Game messages are gathered over a frame.** `0x004B9920` (a slot in ECX, the id in EDX, flags
  on the stack) starts one in that slot's buffers. Flag 1 picks the second buffer, which goes
  guaranteed. Flag 2 puts `player_index` in place of the slot: the local slot's own buffers carry
  what goes to every player. `player_target_send`'s "message 3" in OpenReliant's names is these
  flags; its id is `0x4D`.
- **The flush.** `0x004B99B0`, called from `mission_paused_frame` (`0x00492114`) and `0x004BBEF0`
  (`0x004BC308`), ends every buffer with id 0 and sends it through `0x004BCD40` to
  `IDirectPlay4::Send` (`0x004BCD10`, the interface's `+0x68`) from the local DPID `0x005DC5F8`: the
  second buffer with `DPSEND_GUARANTEED`, the first with no flag, `((bits - 1) >> 3) + 1` bytes
  each. Where `0x005DB648` is set, the local slot's buffers go to DPID 0 in one send each; where it
  is clear, the flush first appends them to every other player's buffers, and each player is sent
  only its own.
- **The multicast switch.** `0x004BC390` sets `0x005DB648` from `GetCaps` by
  `DPCAPS_GROUPOPTIMIZED`, which it logs as "Session supports multicasting", and keeps
  `DPCAPS_ASYNCSUPPORTED` in `0x005DD538` ("Check caps : Async supported"). Nothing else writes
  `0x005DB648`.
- **Chat** is none of these: `0x004B9F60` hands the text to DirectPlay's `SendChatMessage`
  (`+0xA0`) in a `DPCHAT`, guaranteed, to every player or to one; it arrives as `DPSYS_CHAT`.

### Slot records

The 8 slot records at `0x005DB650` (the second player table of the DPSYS row above), `0x3C` bytes
each:

| Offset | Holds |
|---|---|
| `0x00` | the player's DPID, 0 for a free slot |
| `0x04` | the name, `0x20` bytes |
| `0x24`, `0x28` | the first buffer and its bit count |
| `0x2C`, `0x30` | the guaranteed buffer and its bit count |
| `0x34` | the player's kills, which `DPIMESSAGE_SENDMYINDEX` (`0x004B7006`) and `DPGMESSAGE_KILLS` (`0x004B7699`) bring; `kills_add` adds to it (`0x004B1512`) |
| `0x38` | the player's deaths in a deathmatch, which `DPGMESSAGE_KILLS` brings; `0x004B1580` adds to it (`0x004B15AB`). The local player's own pair is `skull_count` and the `MISS` dword at `0x030` (see [The `MISS` record](#the-miss-record)) |

### Message catalogue

The game names its 80 messages in the table at `0x0050CA94` and logs each as it sends and receives
it. Fields are given in bits, in the order the sender writes them. The widths are checked against
both the sender and the handler, except where marked; a field named here was checked in code, and
the others' meanings are **[open]**. Every call that starts a message is accounted for: 26 direct
calls of `0x004B9B40`, and 57 of `0x004B9920`, of which four, with id 0, are the flush's ENDs and
two lie in code Ghidra left outside any function (`0x004BB20F` in `0x004BB200`, `0x004BB25D` in
`0x004BB230`). Ids 5, `0x29` and `0x2F` have handlers but no direct sender: no call passes them as
a constant. **[inferred]** that none is sent with an id worked out at run time.

#### Session messages

Each goes guaranteed as a packet of its own. The host is the machine with `net_session` 1, and
`0x005DC15C` holds its DPID, which NEWHOST's handler sets.

| Id | Name | Sent by, to | Fields | Received at |
|---|---|---|---|---|
| `0x00` | `DPMESSAGE_END` | the end of every packet | | `0x004B9507`, which returns |
| `0x01` | `DPIMESSAGE_START` | `0x004B9C40`, `WinMain`, to one player | 5 | `0x004B7264`, into `0x005DCC04` |
| `0x02` | `DPIMESSAGE_SETPLAYER` | `0x004BA610`: the host, in `WinMain` and in answer to `0x06`, to one player | 4 the slot; 4 `player_slots`, outside a deathmatch | `0x004B7B3E`: sets `player_index` and `player_slots`, and answers with `0x11` |
| `0x03` | `DPIMESSAGE_READY_TO_START` | `0x004BA1D0`: the sessions screen, and in answer to `0x15`; to every player | 5 | `0x004B70EE` |
| `0x04` | `DPIMESSAGE_UNREADY_TO_START` | `0x004BA240`, the sessions screen | 5 | `0x004B71A8` |
| `0x05` | `DPIMESSAGE_GAMEINDEX` | nothing | (9, read into `player_index`) | `0x004B7295` |
| `0x06` | `DPIMESSAGE_REQGAMEINDEX` | `0x004B9CC0`: `WinMain`, on a deathmatch's other machines, to the host | | `0x004B72B0`: gives the asker the first free slot of the 8 in a `0x02` and puts it there ("%s has joined the game") |
| `0x07` | `DPIMESSAGE_REQMISSPEC` | `0x004BA1B0`: the sessions screen, to the host | | `0x004B727E`: the host answers with `0x08` |
| `0x08` | `DPIMESSAGE_SENDMISSSPEC` | `0x004BA2D0`: the host, from the sessions screen, after a load on the saved games screen, and in answer to `0x07`; to every player | 256 `call_sign`; `0x640`, the 200 bytes at `0x00524C94`; 8 `mission_number` | `0x004B7521`: the call sign into `0x00524980`, the bytes into place, the number into `mission_number`; sets `0x005DCCF9` |
| `0x09` | `DPIMESSAGE_SENDEXTRAMISSSPEC` | `0x004BA310`: the host, as a co-op campaign starts; to every player | `0x800`, the variables from `0x0052A3F0`; 32, the saved game's `PILO`; 96, its `ALPH` | `0x004B756C`, into the same places |
| `0x0A` | `DPIMESSAGE_REQWORLDSTATE` | `0x004BAC10`: `WinMain`, on a deathmatch's other machines, to the host | | `0x004B736E`: answers with `0x0B` |
| `0x0B` | `DPIMESSAGE_SENDWORLDSTATE` | `0x004BAC30`, the answer | many; **[open]** in full | `0x004B8AD2` |
| `0x0C` | `DPIMESSAGE_sPING` | `0x004BA360`, from `0x004BBE80`, to each player | 4 | `0x004B77D2`: answers with `0x0D` |
| `0x0D` | `DPIMESSAGE_cPING` | `0x004BA3E0`, the answer | 4 | `0x004B77F2` |
| `0x0E` | `DPIMESSAGE_SYNC_START` | `0x004BA450`: the host, to each other player | 8 | `0x004B776A`: into `0x005DCCF4`, and sets `0x005DCCF8` |
| `0x0F` | `DPIMESSAGE_SENDLOADOUT` | `0x004BA490`, `WinMain`, to every player | 4 `player_index`; `0x2A0`, its `player_loadouts` record | `0x004B778B`, into that slot's record |
| `0x10` | `DPIMESSAGE_NEWHOST` | `0x004BA670`: the DPSYS handler, and the host in answer to `0x14`; to every player | 3; 32 | `0x004B8FF1`: the sender's DPID into `0x005DC15C`, the fields into `0x005DB834` and `0x005DD7EC` |
| `0x11` | `DPIMESSAGE_SENDMYINDEX` | `0x004B9BC0`: the host in `WinMain`, and the answer to `0x02`; to every player | 4 `player_index`; 32 `skull_count` | `0x004B7006`: puts the sender in that slot (`0x004B5740`) and keeps the kills at its record's `+0x34` |
| `0x12` | `DPIMESSAGE_REQPLAYERSHIP` | `0x004B9D00`: `WinMain`, on a deathmatch's other machines; to every player | | `0x004B737E`: answers with `0x13` |
| `0x13` | `DPIMESSAGE_SENDPLAYERSHIP` | `0x004B9D20`: `WinMain`, and the answer | 4 `player_index`; 4 from `0x0050C2E8` | `0x004B73A8` |
| `0x14` | `DPIMESSAGE_WHOISHOST` | `0x004B9CE0`: joining; to every player | | `0x004B70BB`: the host answers with `0x10` |
| `0x15` | `DPIMESSAGE_AREYOUREADY` | `0x004B9D60`: joining; to every player | | `0x004B759E`: answers with `0x03` |
| `0x16` | `DPIMESSAGE_KICKOUT` | `0x004B9D80`: the sessions screen, to one player | | `0x004B7626` |
| `0x17` | `DPIMESSAGE_IAMDEAD` | `0x004B9DA0`: `WinMain`, as a co-op campaign ends for the player; to every player | | `0x004B75E7` |
| `0x18` | `DPIMESSAGE_REQTEAMCOLOUR` | `0x004B9DF0`: joining, and the DPSYS handler; to every player | | `0x004B785A`: answers with `0x19` |
| `0x19` | `DPIMESSAGE_SETTEAMCOLOUR` | `0x004B9E10`: the answer, and `0x004BCC90` | 4 | `0x004B78B1` |
| `0x1A` | `DPIMESSAGE_REQINMAINGAME` | `0x004B9E40`: `mission_run`; to every player | | `0x004B7913`: answers with `0x1B` |
| `0x1B` | `DPIMESSAGE_SETINMAINGAME` | `0x004B9E60`: `mission_run`, and the answer | 1 | `0x004B7963` |

#### Game messages

Gathered over the frame. "Everyone" is flag 2 or the local slot; "guaranteed" is flag 1.

| Id | Name | Sent by | Fields | Received at |
|---|---|---|---|---|
| `0x1C` | `DPGMESSAGE_LANDING` | `0x004BA2B0`, everyone, guaranteed | | `0x004B89E8` |
| `0x1D` | `DPGMESSAGE_POSITION` | `0x004BB2D0`, everyone, guaranteed on one path | many, with widths from registers; **[open]** in full | `0x004B7D44` |
| `0x1E` | `DPGMESSAGE_CREATEBULLET` | `0x004BBA00`, everyone | 9; 6, the object's `+0x144`; 1; 8; 8; where the 1 is set, 9 and 6 from `+0x04` and `+0x06` of the record the object's `+0x684` points to | `0x004B8271` |
| `0x1F` | `DPGMESSAGE_CHAFF` | `0x004B9ED0`, everyone | 9; 4; 8 | `0x004B7B89` |
| `0x20` | `DPGMESSAGE_SUBOBJHIT` | `0x004BBA00`, everyone, guaranteed or not | 9; 9, the object's `+0x694`; 8; 16 | `0x004B8369` |
| `0x21` | `DPGMESSAGE_SUBOBJSTRENGTH` | `0x004BBA00`, everyone, guaranteed or not | 9; 8; then **[open]** | `0x004B84D5` |
| `0x22` | `DPGMESSAGE_SHIELDHIT` | `0x004BBA00`, everyone | 9; 9, the object's `+0x694`; 8; then a loop of up to 8 (`0x004BBC92`), **[open]** in full | `0x004B86D2` |
| `0x23` | `DPGMESSAGE_SHIELDSTRENGTH` | `0x004BBA00`, everyone | 9; 9, the object's `+0x694`; then pairs of 7 in a loop (`0x004BBB6D`), **[open]** in count | `0x004B8592` |
| `0x24` | `DPGMESSAGE_MISSILEPOSITION` | `0x004BA7C0`, a slot its caller gives; `0x004BBA00` also starts one (`0x004BBAF2`, everyone) and returns without writing its fields, **[open]** | 8; 96 | `0x004B88C2`: the 96 into the object's `+0x84`, or skipped |
| `0x25` | `DPGMESSAGE_JUMPOUT_REQ` | `0x004BAAC0`, everyone, guaranteed | | `0x004B8944` |
| `0x26` | `DPGMESSAGE_WARPOUT_REQ` | `0x004BAAD0`, everyone, guaranteed | | `0x004B899B` |
| `0x27` | `DPGMESSAGE_APP_PAUSE` | `net_send_pause`, everyone, guaranteed | 1, the pause; 4, `pause_reason` | `0x004B8A1D` |
| `0x28` | `DPGMESSAGE_ACT_SPHERE_HIT` | `0x004BAB30`, everyone | 3 | `0x004B8AB3` |
| `0x29` | `DPGMESSAGE_SPAWNPOSITION` | nothing | | `0x004B8D8C` |
| `0x2A` | `DPGMESSAGE_RESYNC_DMSCENARIO` | `0x004BAEF0`, everyone, guaranteed | 3 | `0x004B8DA5` |
| `0x2B` | `DPGMESSAGE_DM_REQUEST_RESYNC` | `0x004BAF20`, a slot its caller gives, guaranteed | | `0x004B8D96` |
| `0x2C` | `DPGMESSAGE_DM_SEND_RESYNC` | `0x004BAEB0`, everyone, guaranteed | 3; 9 | `0x004B8DCF` |
| `0x2D` | `DPGMESSAGE_TAGBOMBOWNER` | `0x004BAF40`, everyone, guaranteed | 4; 4 | `0x004B8E03` |
| `0x2E` | `DPGMESSAGE_TAGBOMBEXPLODES` | `0x004BAF80`, everyone, guaranteed | | `0x004B8E55` |
| `0x2F` | `DPGMESSAGE_IONCANNONROTATION` | nothing | (32, which the handler reads into a local and does not use) | `0x004B8E61` |
| `0x30` | `DPGMESSAGE_IONCANNONSTATE` | `0x004BAFC0`, everyone, guaranteed | 3 | `0x004B8EAA` |
| `0x31` | `DPGMESSAGE_DISEASED` | `0x004BAFF0`, everyone, guaranteed | 3; 1 | `0x004B8EE3` |
| `0x32` | `DPGMESSAGE_SETSHADOW` | `0x004BB030`, everyone, guaranteed | 4 | `0x004B8F13` |
| `0x33` | `DPGMESSAGE_KILLEDBYSHADOW` | `0x004BB060`, everyone, guaranteed | 3 | `0x004B8F41` |
| `0x34` | `DPGMESSAGE_DEATHSPEWBEACONS` | `0x004BB090`, everyone, guaranteed | 3 | `0x004B8F60` |
| `0x35` | `DPGMESSAGE_DROPPEDCOMMSRELAY` | `0x004BB0C0`, everyone, guaranteed | 3 | `0x004B8F7F` |
| `0x36` | `DPGMESSAGE_TRIGGERNUKE` | `0x004BB130`, everyone, guaranteed | 3 | `0x004B8FD2` |
| `0x37` | `DPGMESSAGE_cSCRIPTSYNC` | `0x004BA410`, a slot its caller gives, guaranteed | 3 | `0x004B7A18` |
| `0x38` | `DPGMESSAGE_SYNC_SCRIPT_START` | `0x004BA520`, a slot it is given, guaranteed | 8 | `0x004B776A`, SYNC_START's handler |
| `0x39` | `DPGMESSAGE_AI_DECISION` | `0x004BA560`, everyone | 9, the slot; 11, the delay; 8, a value; then an order's 26-byte entry: 8, the order's number; where the number is not 105 (Fight, `0x69`; `0x004BA5B1`), 192, the entry's other 24 bytes; where it is, 9 the target (`+0x04`), 8 the component (`+0x06`), 5 from `+0x0E` and 11 from `+0x0A` | `0x004B7A46`: rebuilds the entry (the same branch at `0x004B7A9F`; for Fight it also sets the entry's byte `+0x0F` to 1, `0x004B7B17`) and queues the order with `order_queue` (`0x00402660`) for that slot, due after the delay, with the value |
| `0x3A` | `DPGMESSAGE_HOJ` | `0x004B9C70`, everyone, guaranteed | 9; 1; 1 | `0x004B7632` |
| `0x3B` | `DPGMESSAGE_KILLS` | `0x004B9F20`, everyone | 32, `skull_count`; 32, the dword at `0x00562DF8`, the player's deaths in a deathmatch | `0x004B7679`: adds the differences to the sender's slot record `+0x34` (`kills_add`) and `+0x38` (`0x004B1580`, which acts only in a deathmatch) |
| `0x3C` | `DPGMESSAGE_PICKEDUP_OBJECT` | `0x004BA0F0`, everyone, guaranteed | 3; 9 | `0x004B76C8` |
| `0x3D` | `DPGMESSAGE_POWERUP_TRIGGERED` | `0x004BA140`, everyone, guaranteed | 3; 4 | `0x004B7714` |
| `0x3E` | `DPGMESSAGE_RESPAWN_PICKUP` | `0x004BA180`, everyone, guaranteed | 5 | `0x004B7748` |
| `0x3F` | `DPGMESSAGE_ATTACKMYTARGET` | `0x004BA040`, one player | 9 | `0x004B7C46` |
| `0x40` | `DPGMESSAGE_BACKOFF` | `0x004BA080`, one player | 9 | `0x004B7CC0` |
| `0x41` | `DPGMESSAGE_HELPMEOUT` | `0x004BA0C0`, everyone or one player | | `0x004B7D18` |
| `0x42` | `DPGMESSAGE_ECMACTIVE` | `0x004BAB90`, everyone, guaranteed | 1 | `0x004B9059` |
| `0x43` | `DPGMESSAGE_SPECTRALSHIELDSACTIVE` | `0x004BABC0`, everyone, guaranteed | 1; 5 | `0x004B90A2` |
| `0x44` | `DPGMESSAGE_CLOAKACTIVE` | `0x004BAB60`, everyone, guaranteed | 1 | `0x004B901D` |
| `0x45` | `DPGMESSAGE_PLAYEREJECTED` | `0x004BB160`, everyone, guaranteed | 9 | `0x004B9118` |
| `0x46` | `DPGMESSAGE_LAUNCHMISSILE` | `0x004BB190`, everyone, guaranteed | 9; 4; 8; 9; 6 | `0x004B9141` |
| `0x47` | `DPGMESSAGE_SCRIPTSYNCREADY` | `0x004BB200`, everyone, guaranteed | 7 | `0x004B92BF` |
| `0x48` | `DPGMESSAGE_SCRIPTSYNCRESTART` | `0x004BB230`, one player, guaranteed | 7; 8 | `0x004B92F1` |
| `0x49` | `DPGMESSAGE_FRIENDLYFIRE` | `0x004BB920`, everyone, guaranteed | 1 | `0x004B933E` |
| `0x4A` | `DPGMESSAGE_RIPPERSYNC` | `0x004BB290`, everyone, guaranteed | 9; 4 | `0x004B93B7` |
| `0x4B` | `DPGMESSAGE_PROXMINE` | `0x004BB0F0`, everyone, guaranteed | 3; 9 | `0x004B8F9E` |
| `0x4C` | `DPGMESSAGE_PLAYERGONE` | `0x004BB950`, everyone, guaranteed | 4, a slot | `0x004B93F6`: for the local player's slot, `mission_ending` 9; for another's, removes that player as `DPSYS_DESTROYPLAYERORGROUP` does (`0x004B6890`) |
| `0x4D` | `DPGMESSAGE_PLAYERTARGET` | `player_target_send`, everyone, guaranteed | 9; 7 | `0x004B943C` |
| `0x4E` | `DPGMESSAGE_NOVACANNONFIRED` | `0x004BB9C0`, everyone, guaranteed | 3, `player_index`; 32, the charge, from the player's object's `+0x148` | `0x004B949E`: `nova_release` (`0x0047B3D0`) for that player's object, at that charge |
| `0x4F` | `DPGMESSAGE_DROPPICKUP` | `0x004BAF90`, everyone, guaranteed | 9 | `0x004B8E82` |

The entry `0x39` carries is OpenReliant's `OrderEntry`, whose layout, and Fight's number 105, come
from its `docs/engine/orders.md`.

### Session set-up

- **Joining** (`0x004BC720`): `Open` (`+0x60`, "Joining Session"), `CreatePlayer` (`+0x18`) into
  `0x005DC5F8` ("Creating Player"), `EnumPlayers` (`+0x30`), then WHOISHOST, AREYOUREADY and
  REQTEAMCOLOUR. **Leaving** (`0x004BC9A0`): `DestroyPlayer` (`+0x24`), then `Close` (`+0x10`).
- **The sessions screen** (`0x0043CA50`) sends READY_TO_START and UNREADY_TO_START, KICKOUT, and
  REQMISSPEC, which the host answers with SENDMISSSPEC to every player.
- **`WinMain`** (`0x004A8B10`) then starts the game by `0x00582E8C`, which it logs as
  `deathmatch %d`:
  - **A co-op campaign** (0). Every machine takes the rank, tier, kills, medals and ratings from its
    own profile, with `difficulty` 0. The host bars joining (`0x004BCA00` sets
    `DPSESSION_JOINDISABLED`), sends SENDEXTRAMISSSPEC and a START to each other player, and every
    machine saves the restart point. For each mission the host takes slot 0 and sends SENDMYINDEX
    and a SETPLAYER to each other player, which answers with its own SENDMYINDEX; every machine
    sends SENDLOADOUT; then the host sends START and SYNC_START to each other player, and the
    others wait for SYNC_START (`0x005DCCF8`) or the session's loss (`0x005DCCFC`). As a mission
    ends, a machine sends IAMDEAD (`0x004B9DA0`) for `mission_ending` 1 (killed), 3 (captured), 5
    (a total failure), 6 (sent home for destroying a friend) and 7 (**[open]**: OpenReliant's
    `mission_ending` does not name it, but its `friendly_fire_send_home` (`0x00474B40`) gives "the
    mission's ending 6, or 7 where +0x678 is 3", so 7 is likely a variant of being sent home), and
    for 2 at the third pickup (`pickup_count`); not for 4 (leaving from the pause menu) or 9.
  - **A deathmatch** (nonzero). The host takes slot 0. Each other machine sends REQGAMEINDEX and
    waits for its slot ("DP: Waiting for player object"), sends REQWORLDSTATE and waits for the
    world ("Waiting for world state"), then sends REQPLAYERSHIP and SENDPLAYERSHIP.

## Saved games — EA-IFF

Saves are standard **EA-IFF**: each chunk is `{ FOURCC tag, u32 size }` (the size big-endian) with
word-aligned bodies.

- `'FORM'` = `0x4D524F46`; top-level form `'SAVE'` = `0x45564153`; mission chunk `'MISS'` = `0x5353494D`.
- Path: `saves\%sGAME%02d.IFF` (the `%s` prefix is the active profile name).
- Reader stack: `FUN_00490930` / `FUN_004909D0` / `FUN_00490C40` / `FUN_0045E8D0`.
- Writer: `FUN_00475650` (`game_save`; `gameflow.cpp`, which its allocation at `0x0047569D` names).
  It first writes a `0x1400`-byte block to `saves\test.bin` and returns false unless it can create
  the file and write all of it; then it deletes the file and writes the save. A short write leaves
  `test.bin` behind: that path closes the file and returns without removing it (`0x004756CC`).
- Loader `FUN_00475430` walks a dispatch table of 5 rows `{ FOURCC, dest, size }` at `0x00500A20`
  (the first row's destination is at `0x00500A24`). It takes each chunk's size from the file and
  ignores the table's size column. This line gave the table as `PTR_DAT_00500A24` until 2026-09-29.

### File layout

`game_save` (`0x00475650`; the slot in ECX, the name in EDX) writes `saves\<call_sign>GAME<slot>.IFF`
(`sprintf` at `0x00475710`), one chunk at a time through `0x00475930`:

| Offset | Size | Holds |
|---|---|---|
| `0x00` | 4 | `FORM` |
| `0x04` | 4 | the file's length less 8, big-endian, written last (`0x0047590C`) |
| `0x08` | 4 | `SAVE` |
| `0x0C` | | the chunks `NAME`, `MISS`, `VERS`, `VARS`, `PILO` and `ALPH`, in that order |

Each chunk is its tag in ASCII, the body's size as a big-endian dword, the body, and one zero byte
after a body of odd size (`0x00475A20`). Only the sizes pass through the byte swap `0x00490D80`;
the bodies are the game's memory as it stands, little-endian.

| Chunk | Size | Body |
|---|---|---|
| `NAME` | the name and its terminator | the name `game_save` is given |
| `MISS` | `0x17C` | the campaign record at `0x00562DC8`: see [The `MISS` record](#the-miss-record) |
| `VERS` | 4 | 1, which `game_save` sets (`0x0047589F`) and nothing reads |
| `VARS` | `0x78` | `saved_variables` (`0x00562F78`): the 25 game variables the save keeps (16 to 21, 5, 22, 23, 6 to 8, 11 to 13, 24 to 27, 29 to 32, 34 and 36), then 5 dwords that `game_save` never writes and that lie in zero-filled data |
| `PILO` | 4 | the first entry of the campaign's pilot pool: see [`PILO` and `ALPH`](#pilo-and-alph) |
| `ALPH` | `0xC` | the player's wing at `0x0058A958`: six pilots, the player's -1 first |

The five chunks after `NAME` are the rows of the table at `0x00500A20` (12 bytes a row: tag,
address, size), which `game_save` walks at `0x004758C6`. A saved game is therefore 572 bytes and
its `NAME` chunk. **[open]** The layout is read from the code alone: no saved game has been checked
against it yet.

### Loading

`game_load` (`0x00475430`; the path in ECX) finds the `SAVE` form (`0x004909D0`), then looks each of
the table's five tags up from the start of that form (`0x00490C40`) and reads the chunk into the
row's address (`0x0045E8D0`). So:

- the chunks may come in any order, and a missing one leaves its place as it was;
- `NAME` is never read;
- the length read is the chunk's own size in the file (`0x00490BB0` keeps it at the reader's
  `+0xCC`), not the table's, so a chunk longer than the game writes runs past its place.

It then clears the variables 0 to 31 at `0x0052A3F0` and puts back the 25 from `saved_variables`.

### The `MISS` record

The `0x17C` bytes from `0x00562DC8`, with widths from the instructions that use them. The lists by
mission take `mission_number` from 1: mission n is at the list's address less 2, plus 2n.

| Offset | Address | Type | Holds |
|---|---|---|---|
| `0x000` | `0x00562DC8` | i32 | `mission_number` |
| `0x004` | `0x00562DCC` | char[32] | `call_sign` |
| `0x024` | `0x00562DEC` | i32 | the rank: the highest place in `rank_kills` that `skull_count` has reached. `mission_end_record` raises it and never lowers it (`0x00475B14`) |
| `0x028` | `0x00562DF0` | i32 | `campaign_tier` |
| `0x02C` | `0x00562DF4` | i32 | `skull_count` |
| `0x030` | `0x00562DF8` | i32 | the player's deaths in a deathmatch: where the local player's own ship explodes in a deathmatch, `0x004B1580` adds 1 (`0x00408866`, in OpenReliant's `explode_ship_init`), and `DPGMESSAGE_KILLS` sends it after `skull_count` (`0x004B9F20`); the other players' deaths are in their slot records' `+0x38` (see [Slot records](#slot-records)). `campaign_new` clears it, and otherwise it is used only in a deathmatch: `FUN_004AE860` clears it, `FUN_004AF650` and `FUN_004B06E0` read it, and `FUN_004B09A0` sets it. `FUN_004AF650`, the deathmatch scoreboard, ranks the players by kills and then by fewer of these, and shows it as a column only in a deathmatch. The campaign never sets it: the medal writer, which indexes from this address, is never called with medal 0 (`0x00475B5D`) |
| `0x034` | `0x00562DFC` | i32[6] | the medals of `medal_of_mission`: medal n sets the dword at `0x00562DF8 + 4n` to 1 (`0x00475A40`), where the mission is rated a success with its bonus and did not end in a pickup (`mission_ending` 2) |
| `0x04C` | `0x00562E14` | i32[6] | a second set, from the table at `0x0050099F`: missions 7, 11, 19, 21 and 25 set the dword at `0x00562E10 + 4n` to 1 for n from 1 to 5 as they end rated anything but a total failure (`0x00475A50`). The sixth is never set. `medal_display` reads both sets. **[inferred]** that these are its ribbons |
| `0x064` | `0x00562E2C` | i16[28] | each mission's `mission_success` as it ended (`0x00475B43`); -1, as `campaign_new` sets them, for a mission not flown |
| `0x09C` | `0x00562E64` | i16[28] | `mission_kills`, counted from mission 0 (below) |
| `0x0D4` | `0x00562E9C` | i16[28] | `pickup_count`'s count as each mission ended in a pickup (`0x00475A80`) |
| `0x10C` | `0x00562ED4` | i16 | the campaign's pickups, which `pickup_count` counts |
| `0x10E` | `0x00562ED6` | i16[28] | the rank each mission promoted the pilot to, 0 where it did not (`0x00475B1A`) |
| `0x146` | `0x00562F0E` | 2 bytes | **[open]** nothing refers to them |
| `0x148` | `0x00562F10` | i32 | a seed: the multiplayer sessions screen sets it from `frame_start` (`0x0043D56C`), and `0x00441460` passes it to `srand` (`0x004CF548`, as OpenReliant's `libcmt.zig` names it) |
| `0x14C` | `0x00562F14` | i16 | `difficulty` |
| `0x14E` | `0x00562F16` | i16 | `pilot_female` |
| `0x150` | `0x00562F18` | i16 | a choice of the loadout screen's, which it reads into `0x00523E68` (`0x00441AA0`) and writes back (`0x00447730`) |
| `0x152` | `0x00562F1A` | 40 bytes | more of the loadout's choices, read as words (`0x00442CC0`, `0x00449BB0`), all -1 from `campaign_new`. **[open]** what each of these and the word before hold. They are the 42 bytes `restart_load` keeps |
| `0x17A` | `0x00562F42` | 2 bytes | **[open]** nothing refers to them |

`mission_kills` is the one list counted from mission 0: `kills_add` counts at `0x00562E64` plus
twice `mission_number` (`0x004B1534`), where the other lists sit 2 bytes lower, so mission 1's kills
are at offset `0x09E`. It counts only for missions 0 to 27 (`0x004B152D` to `0x004B1532`), so
mission 28's kills are not recorded.

### `PILO` and `ALPH`

- `0x005047D0` is the campaign's pilot pool: 65 entries of 4 bytes, each a word (the pilot), a byte
  (2 free, 1 taken) and a zero byte. `PILO` keeps only the first entry, 4 of the 260 bytes, and so
  does the network's copy (below).
- `0x0058A958` is the player's wing: six words, the player's -1 first, then five wingmen.
  OpenReliant's `campaign_pilots_reset` (`0x0049CD20`) sets both afresh for a new campaign, and its
  `objects.md` has a destroyed pilot taken off the wing and marked lost in the pool.
- `update_pilots` (`0x0049CD70`; its assertion at `0x0049CE16` reads
  `Uh-Oh!  update_pilots has run out of replacement pilots`) sets the
  wing's fifth and sixth pilots by `mission_number`, then fills each of the second to sixth places
  that holds -1 (a pilot lost) with the first free pilot of the pool, and marks that one taken.
  `mission_end_record` calls it (`0x00475BE8`), and so does `0x00493DCC`.
- **[open]** How this shows in a campaign, for example a replacement wingman whom a load brings
  back.

### Save slots

- The saved games screen (`0x00431730`) lists the slots from 00 (`0x004315C0`) and stops at the
  first without a file (`0x00431630`), at most 100. It reads only `NAME` and `MISS` of each, `MISS`
  by its own size into a 380-byte buffer on the stack: the name, the call sign and
  `mission_number` for the row, and for the chosen row the rank, the tier and the medals (offsets
  `0x24`, `0x28` and `0x34`).
- The date a row shows is the file's last write time, in local time (`GetFileTime`). Nothing in
  the file holds a date.
- Slot 00 is the autosave. As `mission_number` moves on, `mission_end_record` saves to it outside a
  network session (`net_session` 0, `0x00475BF4`), named AUTOSAVE: Mission (string `0x18A`) and the
  next mission's number as the player knows it, from the table at `0x004E5C78` by file number
  (`0x00475C28`). In the saving mode the screen gives no way to pick or rename slot 00
  (`0x00431D44`).
- In the saving mode, item 11 of the screen's hit test (`0x0043EB30`) saves at once to the next
  slot, the count, as Empty Save Game (string `0x179`, `0x00432037`), then takes the name, which
  saves over it (`0x00431C34`). Leaving the screen any other way before then removes the new file
  (`0x004322EC`, `0x0043238C`, `0x004323B3`, `0x004323F3`).
- Slot 100 is the restart point: OpenReliant's `restart_save` (`0x00475D20`) saves it named
  `restart`, and `restart_load` (`0x00475D30`) loads it but keeps the 42 bytes at `0x00562F18`.

### Saves in a network game

- After a load on the saved games screen the host (`net_session` 1) sends
  `DPIMESSAGE_SENDMISSSPEC` (`0x004BA2D0`): the call sign, the 200 bytes at `0x00524C94` and
  `mission_number`, which the others take as their own.
- As a co-op campaign starts, `DPIMESSAGE_SENDEXTRAMISSSPEC` (`0x004BA310`) carries the 64 dwords of
  the variables from `0x0052A3F0`, then `PILO`'s 4 bytes and `ALPH`'s 12, into the same places as
  the file. See the [message catalogue](#message-catalogue).

## Profile & face films

- **`profile.bin`** = a single **`0xD0` (208) byte** blob (`DAT_00562CF8`; `FUN_004751B0` /
  `FUN_00475390` / `FUN_004753F0`). It leads with `mission_number` (`DAT_00562CF8`); the profile
  name is at +4 (`DAT_00562CFC`) and becomes the `%s` prefix for save files. This line said it
  leads with the name until 2026-09-29.
- Its layout is the [`MISS` record](#the-miss-record) less the dword at `0x030`: at its end,
  `mission_end_record` (`0x00475A90`) copies `MISS` offsets `0x000` to `0x02F` and `0x034` to
  `0x0D3` to the profile's `0x00` to `0xCF`, and `profile_save` (`0x004753F0`) writes it.
- **`pilots\%s.fm8`** are the head-movement ("face") films the radio window plays with a line, not
  pilot files. `FUN_00453DE0` (OpenReliant's `permission_to_land`) formats one into the radio queue
  at `0x004542E9`, as the other radio routines do. This line called them pilot files and
  `FUN_00453DE0` a killer-record writer until 2026-09-29.

## Config (cross-ref)

Key/joystick binds live in `[KeyConfig]`/`[JoyConfig]` (defaults in `sdefault.txt`); audio in
`[Sound]`; display in `[Device]` + `dmodes.bin`. See
[Audio, Video & Input](Audio-Video-and-Input) and
[Renderer, Display & Widescreen](Renderer-Display-and-Widescreen).

## Open items

- **Saves.** The layouts above are read from the code alone; a real saved game and a real
  `profile.bin` should be checked against them. Also open: which medal
  each word of the two award sets at `0x034` and `0x04C` stands for; what the loadout's word at
  `0x150` and its 40 bytes at `0x152` hold; the unreferenced bytes at `0x146` and `0x17A`.
- **Network.** The meaning of most game messages' fields (their widths are certain), which needs
  their callers read; `DPIMESSAGE_SENDWORLDSTATE` (`0x004BAC30`) and `DPGMESSAGE_POSITION`
  (`0x004BB2D0`) in full, as their widths come from registers; the loop counts of `0x004BBA00`'s
  SHIELDHIT and SHIELDSTRENGTH; whether the caller of `0x004BBA00` writes the fields of the
  MISSILEPOSITION it starts at `0x004BBAF2`; what START's 5 bits and SYNC_START's 8 hold; what the
  200 bytes at `0x00524C94` hold (the sessions screen `0x0043CA50` and the loadout `0x0044B950`
  write them with the call sign); what `0x004BCA70`, `0x004BCAE0` and `0x004BCB50` change in the
  session's flags; and which source file holds `0x004B6A80` and `0x004B6E50`.

---

**Licence** — this page is licensed **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**:
use it in any project, whatever that project's own licence, with attribution. Code and tools in
[Starlancer-OSS](https://github.com/LordBlacksun/Starlancer-OSS) remain GPL-3.0-only, and the
**[Game Reference](Game-Reference)** pages are CC BY-SA 3.0, as they derive from the Starlancer
Fandom Wiki. *StarLancer, its code and its assets belong to their owners; no licence here covers
them.*
