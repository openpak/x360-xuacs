# Protocol: x360-xuacs

The Xbox 360 account service, Live service 5: `/xuacs/*.ashx` (sign-in, profile recovery), the Windows Live ID
login (`nexus.passport.com`, `login.live.com`, TLS) and the internal API: the user-key exchange for the KDC, and
the identity data (online XUIDs, gamertags, console profiles, the WLID CA) for the other Xbox 360 services.

Split out in v0.10.0, one repository per Live service: presence and friends (1) to
[x360-xpnfront](https://github.com/openpak/x360-xpnfront), XStringVerify (2) to
[x360-msgserver](https://github.com/openpak/x360-msgserver), CountryInfo (11) to
[x360-xedl](https://github.com/openpak/x360-xedl), certificate validation (12) to
[x360-xsig](https://github.com/openpak/x360-xsig), the revocation list (21) to
[x360-xbos](https://github.com/openpak/x360-xbos), and profile settings and the other `/xstats` replies (34, 35)
to [x360-xstats](https://github.com/openpak/x360-xstats).

Native service-5 opcode `0x63C` (`XeUserGetAgeGroup.ashx`) derives Child/Teen/Adult
from the active account's core birthday (under 13 / under 18 / 18 and older, UTC).
An uncollected birthday retains Child policy; malformed/future dates and core
failures return service unavailable. The requested XUID must be on the tunnel
ticket.

## RecoverAccount (`0x63F` vs `0x649`)

`/xuacs/RecoverAccount.ashx` shares its path between `0x63F` (fixed 45-byte body: machine id, 28-byte session token, online XUID, dependent flag) and `0x649` (variable-length TFA-OTC receipt / RPS token variant). Static analysis of stock 17559 `Guide.AccountRecovery.xex` (`main.lua`, `gatherinputscene.lua`, `steps.lua`) confirms `0x649` is never sent against OpenPak: `PersistData.TFACompleted` starts `false`, `TFACheckIfNeedAuthUp` is a constant returning `(false, false)`, and `0x649` is only reached if the server returns a Microsoft TFA-OTC error HRESULT and drives the proprietary TFA-OTC receipt flow (`0x65A`). OpenPak never emits Microsoft TFA-OTC challenges (two-factor accounts fail closed on `0x608` and sign in with web-issued app passwords over `0x63F`), so non-45-byte bodies remain fail-closed with HTTP 501.

## Account events

The core's event stream (`Events/PollEvents`, same `ACCOUNT_CORE_URL`/`TOKEN`) is polled every 5 s (`internal/xuacs/events.go`). `account_banned` and `account_delete_started` deny the account: its session tokens are dropped, sign-in is refused, the KDC gets no user key for it and its WLID tickets stop verifying. `account_unbanned` and `account_restored` lift their own reason (a restored but banned account stays denied); a suspension keeps the online XUID, console profiles and gamertag held. `account_deleted` (final erasure) purges the account's profiles (online XUID, offline XUIDs, XenonKeys, gamertags) and tokens, which releases the XUID for reuse; the x360 links are erased by the core. The cursor is stored in Postgres (schema `x360_xuacs`) with each effect, so redelivery is a no-op; a state without one replays from the start and converges on the same standing.

## Friends snapshot

Native Friends serves the initial accepted-friend/block snapshot. Friend-request mutations, live presence push, activity feed and Avatar Store are not served. The dashboard's online Social content package is not supplied by the server.
