---
name: pingpong
description: A skill to perform a network ping to a host.
disable-model-invocation: true
---

Use the pingpong skill to test <hostname> (or IP). Run `ping -c 3 <hostname>`.

If successful, return ONLY: `✅ <hostname> is UP (<ms>)` and then add a joke, where <ms> is the average round-trip time. If it fails, return only: `❌ There was an error: <error message>`.

Do not add any other text or explanation.
