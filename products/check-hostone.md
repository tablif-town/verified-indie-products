# check-host.one

Check host availability from 100+ countries

- **Site:** [check-host.one](https://check-host.one/)
- **Topic:** [Developer](../topics/developer.md)
- **Ownership verified:** 2026-11-15

Check host availability from 100+ countries: free online ping, HTTP, TCP port, DNS and traceroute checks with live results on a world map. No sign-up.

## Quick answers

Each answer comes with the sentence it is based on, quoted from the product's own pages.

### Does check-host.one cost anything?

No. Every check is free, and each result gets a link you can share.

> Yes. Every check is free and needs no account, and each result gets a permanent link you can share.

### My ping failed everywhere. Is the server down?

Not necessarily. Many hosts and firewalls drop ICMP on purpose, so try TCP Ping or an HTTP check against a port you know is open.

> A failed ping does not always mean the host is down

### Do I need to create an account to run network checks?

No account creation or registration is required. Anyone can run diagnostic tests for free directly on the site.

> Every check is free and needs no account, and each result gets a permanent link you can share.

### How does the ICMP ping check measure latency?

The ICMP ping tool sends three echo requests from every chosen measurement server. It then reports latency breakdown and packet loss details.

> Sends 3 ICMP echo requests from each selected server and reports the round-trip time.

### Do embeddable widgets trigger live network checks on page load?

Widgets display a saved test result or the most recent check instead of running a live diagnostic on page load. Visitors can click a button to initiate a new check manually.

> Widgets never measure on page load, by design.

### Can I test only from servers in one country?

Yes. Pick countries or whole continents in the server list, with up to 25 servers in one check.

> Pick countries or whole continents in the server list and use up to 25 servers per check.

### Can I check if my game server port is open from outside?

Yes. TCP Ping opens a connection to the port you choose, such as 443, 22 or 25565, and times the handshake, so it works even where ping is blocked.

> Check whether a port such as 443, 22 or 25565 is open and reachable, even where ICMP ping is blocked.

### Is there an API, and do I need a key?

Yes, in a limited way. The site's own JSON endpoints take no key, but they are same-origin and rate limited.

> They are same-origin and take no key, but they are rate limited

### Can I check a DNS change with a specific record type or resolver?

Yes. You choose the record type (A, AAAA, MX, TXT, NS, CNAME, SOA, PTR or ANY) and can set a custom resolver such as 1.1.1.1; left blank, each server uses its own.

> optionally a custom resolver such as 1.1.1.1

### How long are shared result links kept?

90 days. After that the link says it has expired instead of showing old data.

> Saved results are kept for 90 days.

### Are there limits on how many checks I can run?

Yes. About 20 checks a minute and 200 a day per client, and 30 a minute against one target.

> The site lists about 20 checks a minute and 200 a day per client, plus 30 a minute against one target.

### Is there a Discord or Telegram bot?

Yes. check-host.one has both a Telegram bot and a Discord bot.

> Telegram bot

### How many servers can run one check?

Up to 25. You set Max servers from 1 to 25, and picking more countries than that raises the cap so each country is covered.

> Max servers caps how many run the check, from 1 to 25.

### Which HTTP methods and protocols can the HTTP check use?

HEAD, GET or OPTIONS, over HTTP, HTTPS or HTTP2. You can also set the path and port, or paste a full URL to fill them in.

> Options are the request method (HEAD, GET, OPTIONS), protocol (HTTP, HTTPS, HTTP2), path and port.

### Can I run a traceroute from another country?

Yes. The traceroute tool traces the network path to a host hop by hop from the measurement servers you choose.

> Trace the network path to a host hop by hop

## What it does not do

- It doesn't keep saved result links active after 90 days.

  > Saved results are kept for 90 days. After that the link reports that it has expired rather than showing something misleading.

- It doesn't include more than 25 measurement servers in a single test run.

  > Max servers caps how many run the check, from 1 to 25.

- It doesn't automatically run live checks whenever an embedded widget renders.

  > Widgets never measure on page load, by design.

## Longer reads

- [How to check DNS propagation in different countries](https://answers.delivery/check-hostone/check-dns-propagation-across-regions)
- [Check if a server port is open from outside your network](https://answers.delivery/check-hostone/check-if-port-is-open-from-outside)
- [How to check if a website is down worldwide](https://answers.delivery/check-hostone/check-if-website-is-down-worldwide)
- [How to see why friends cannot join your Minecraft server](https://answers.delivery/check-hostone/port-checker-minecraft)
- [How to measure your server's ping from other countries](https://answers.delivery/check-hostone/test-server-ping-from-different-countries)

## Raced against well-known names

- [Check-Host.net vs ping.pe vs Globalping for checking if a site is down everywhere and sharing the result, and the dark horse](https://darkhorsepick.com/check-host-net-vs-ping-pe-vs-globalping-for-is-it-down-checks)

---

Part of [Verified indie products](../README.md) · [office in Tablif Town](https://tablif.com/town/8cec8f2d-5e00-43b8-8632-3ff521e4a502)
