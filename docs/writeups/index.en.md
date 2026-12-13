# Writeups

Lab and CTF reports, written from a **defensive** angle: what the exercise teaches
about detection, logging or incident response.

## Publication rules

- Only **completed** challenges or personal labs.
- **No live flags**: values are truncated or replaced with `flag{redacted}`.
- No real target, no personal data, no platform token.
- Every writeup states difficulty, tools, and the **limits** of the method.

## Published

| Writeup | Type | Defensive theme |
| --- | --- | --- |
| [Shark1 — PCAP analysis](cylab-shark1.md) | Network forensics | What an analyst can rebuild from a capture |

## Writeup template

```text
1. Context   — platform, category, difficulty, scope
2. Statement — what is provided, without spoilers
3. Approach  — hypotheses, tools, commands
4. Result    — the proof, with sensitive values masked
5. Blue side — logging, detection, reusable lesson
```

Section 5 matters most: a writeup that only says "I found the flag" teaches a blue
team nothing.
