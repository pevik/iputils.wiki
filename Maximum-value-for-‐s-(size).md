| Project version | Commit | Bug | Max `-s` value for `127.0.0.1` | Max `-s` value for `::1` | Note |
| ------- | --- | --- | ----------: | ----: | --- |
| [Busybox](https://git.busybox.net/busybox/tree/networking/ping.c#n955) (probably) >= 1.4.0 | [4a5cf16a3](https://git.busybox.net/busybox/commit/networking/ping.c?id=4a5cf16a368bf513a2c2e3b27821a37d3df3cf89) | | [65535](https://git.busybox.net/busybox/tree/networking/ping.c#n955) | 65535 | |
| [fping](https://github.com/schweikert/fping/blob/develop/src/fping.c#L140) >= 2.4b2_to-ipv6 | | | [65488](https://github.com/schweikert/fping/blob/develop/src/fping.c#L140) | 65488 | Expects [IP header 40 bytes](https://github.com/schweikert/fping/blob/develop/src/fping.c#L138) and [max IP packet 65536 bytes](https://github.com/schweikert/fping/blob/develop/src/fping.c#L137) |
| iputils s20100418 | [6fcbb46 ("ping6: do not allow too large packet size by -s option.")](https://github.com/iputils/iputils/commit/6fcbb46dda912c2ca407076e45b5c8cefdea90c6) | https://bugs.debian.org/166845 | [65528](https://github.com/iputils/iputils/blob/6fcbb46/ping.c#L91-L92) | [127992](https://github.com/iputils/iputils/blob/6fcbb46dda912c2ca407076e45b5c8cefdea90c6/ping6.c#L125) | |
| iputils s20150815 | [25aaaf4 ("Allow ping to use IPv6 addresses")](https://github.com/iputils/iputils/commit/25aaaf4c58b485a5d9ec758a1f170cc5ec4073c4) | [gh#5](https://github.com/iputils/iputils/issues/5) | [127992](https://github.com/iputils/iputils/blob/25aaaf4c58b485a5d9ec758a1f170cc5ec4073c4/ping_common.c#L353) | 127992 | Unified max value |
| iputils s20200821 | [a647e2c ("ping: allow any package size to be defined by user")](https://github.com/iputils/iputils/commit/a647e2cdbd9772bdaed61bf053b6c92c323b6061) | [gh#210](https://github.com/iputils/iputils/issues/210) | [`INT_MAX` (2147483647)](https://github.com/iputils/iputils/blob/a647e2c/ping.c#L449) | `INT_MAX` (2147483647) | |
| [inetutils](https://git.savannah.gnu.org/cgit/inetutils.git/tree/ping) | | | [65399](https://git.savannah.gnu.org/cgit/inetutils.git/tree/ping/ping_impl.h#n19) | [65527](https://git.savannah.gnu.org/cgit/inetutils.git/tree/ping/ping6.h#n21) | |
| **Real max. `-s` working value** (Linux) | - | Linux kernel 6.9 | **65507** | **65527** | |
| Real max. `-s` working value (FreeBSD) | - | FreeBSD 14.1 | **65507** | **9208** (theoretically 131024) | |

| Protocol | Maximum size (bytes) |
| ---------| ------|
| Max. IPv4 packet size | 65535 |
| Max. IPv4 payload | 65515-65475 (depending on header size: 20-60 bytes)
| Max. IPv6 packet size | 65575 |
| Max. IPv6 payload | 65535 (header size: 40 bytes) |
| Max. ICMP payload | **65507** = 65535 (IPv4 packet size) - 20 (min IPv4 header size) - 8 (ICMP header size) |
| Max. ICMPv6 payload | **65527** = 65535 (IPv6 packet size) - 8 (ICMPv6 header size)

Drove my attention due: https://github.com/iputils/iputils/issues/542