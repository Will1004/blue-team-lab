# Writeup — Shark1, PCAP analysis

<div class="scope">
<strong>Context</strong>: network forensics challenge, "The Gauntlet" learning path
(CyLab Security Academy). Difficulty: easy/medium. Scope: file provided by the platform,
no real system. <strong>Flag deliberately masked.</strong>
</div>

## Statement

A capture named `shark1.pcapng` is provided. The goal is to find an `academy{...}`
string travelling through the traffic; the challenge is labelled "network analysis".

## Approach

### 1. Map before searching

```bash
capinfos shark1.pcapng                 # duration, packet count, protocols
tshark -r shark1.pcapng -q -z io,phs   # protocol hierarchy
```

A typical capture of this kind contains few protocols, with one HTTP flow or file
transfer holding the useful information.

### 2. Follow the conversations

```bash
tshark -r shark1.pcapng -q -z conv,tcp
tshark -r shark1.pcapng -Y "http.request" -T fields -e http.host -e http.request.uri
```

The largest flows are rarely the most interesting: a small POST to an unknown host
often tells more than a big download.

### 3. Look for the data, not the word "flag"

```bash
tshark -r shark1.pcapng -Y "http" -T fields -e http.file_data | head
strings -n 6 shark1.pcapng | grep -iE "academy|flag|ctf" | head
```

The string appeared in an HTTP request body, in clear text, unencoded.

### 4. Verify before concluding

```bash
tshark -r shark1.pcapng -Y 'http contains "academy"' -V | head -60
```

Verification rules out a false positive: a flag-looking pattern may come from an
example in a page, a cache, or a duplicated capture.

## Result

String identified: `academy{…}` — **value masked**, per the publication rule.
The challenge was solved on the platform, not in this writeup.

## Blue side

What this capture demonstrates for a blue team:

1. **Clear text still exists on the wire.** HTTP, credentials or secrets in URIs:
   the capture is your last chance to prove it.
2. **Keep PCAPs — but not only PCAPs.** A capture without context (DHCP, DNS, inventory)
   costs hours to reinterpret three weeks later.
3. **Log metadata.** Flows, volumes, domains: enough to prioritise an investigation
   without storing all traffic.
4. **Reusable detection.** An `http contains "<pattern>"` query on the proxy or IDS
   turns a forensics exercise into a monitoring rule.

## Limits

- A single capture: no view of duration or repetition of the behaviour.
- No encryption encountered: the method does not apply as-is to TLS without session keys.
- The challenge is designed to be solved: real traffic is far noisier.
