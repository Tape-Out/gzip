<div align="center">

<h1>gzip</h1>

<a href="https://github.com/Tape-Out/xrspec"><img alt="spec" src="https://img.shields.io/badge/spec-v0.3-2E3440?style=flat-square"></a>
<img alt="lang" src="https://img.shields.io/badge/lang-BSV+BH-4C6A92?style=flat-square">
<img alt="bus" src="https://img.shields.io/badge/bus-flat-5E81AC?style=flat-square">
<a href="LICENSE-MIT"><img alt="MIT" src="https://img.shields.io/badge/MIT-5E81AC?style=flat-square"></a>
<a href="LICENSE-APACHE"><img alt="Apache-2.0" src="https://img.shields.io/badge/Apache--2.0-6D8CB5?style=flat-square"></a>
<a href="LICENSE-MULAN"><img alt="MulanPSL-2.0" src="https://img.shields.io/badge/MulanPSL--2.0-8FC6D6?style=flat-square"></a>

<sub>Decompresses one gzip member fed byte by byte over the register interface, with DEFLATE stored, fixed and dynamic blocks and CRC-32 and size checks.</sub>

</div>

<hr>

<h3>Configuration</h3>

<div align="center">
<table>
<tr><th align="center" valign="middle"><small>Knob</small></th><th align="center" valign="middle"><small>Default</small></th><th align="center" valign="middle"><small>Type / Domain</small></th><th align="center" valign="middle"><small>Description</small></th></tr>
<tr><td align="center" valign="middle"><small><code>winBits</code></small></td><td align="center" valign="middle"><small><code>11</code></small></td><td align="center" valign="middle"><small><code>[10, 11]</code></small></td><td align="center" valign="middle"><small>Parameter winBits</small></td></tr>
</table>
</div>

<details>
<summary><sub>Register Map</sub></summary>

<br />

<div align="center">
<table>
<tr><th align="center" valign="middle"><small>Offset</small></th><th align="center" valign="middle"><small>Register</small></th><th align="center" valign="middle"><small>Description</small></th></tr>
<tr><td align="center" valign="middle"><small><code>0x000</code></small></td><td align="center" valign="middle"><small><code>ctrl</code></small></td><td align="center" valign="middle"><small>start clears the decoder and waits for a new gzip member; interrupt enable</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x004</code></small></td><td align="center" valign="middle"><small><code>status</code></small></td><td align="center" valign="middle"><small>decoder state, input room, output waiting, and the error code</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x008</code></small></td><td align="center" valign="middle"><small><code>din</code></small></td><td align="center" valign="middle"><small>write a compressed byte; only while status.inready is set</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x00C</code></small></td><td align="center" valign="middle"><small><code>dout</code></small></td><td align="center" valign="middle"><small>the next decompressed byte; reading it takes the byte</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x010</code></small></td><td align="center" valign="middle"><small><code>isize</code></small></td><td align="center" valign="middle"><small>bytes decompressed so far</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x014</code></small></td><td align="center" valign="middle"><small><code>crc</code></small></td><td align="center" valign="middle"><small>CRC-32 of the bytes decompressed so far</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x018</code></small></td><td align="center" valign="middle"><small><code>irq_set</code></small></td><td align="center" valign="middle"><small>write 1 to inject software interrupt</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x0F4</code></small></td><td align="center" valign="middle"><small><code>arch_id</code></small></td><td align="center" valign="middle"><small>architecture identifier</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x0F8</code></small></td><td align="center" valign="middle"><small><code>cap</code></small></td><td align="center" valign="middle"><small>hardware capability mask</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x0FC</code></small></td><td align="center" valign="middle"><small><code>version</code></small></td><td align="center" valign="middle"><small>IP version</small></td></tr>
</table>
</div>

</details>

<hr>

<h3>Usage</h3>

```console
$ ran lint gzip
$ ran test gzip
$ ran export gzip -f rdl
```

<hr>

<h3>License</h3>

Licensed under [MIT](LICENSE-MIT), [Apache-2.0](LICENSE-APACHE), or [MulanPSL-2.0](LICENSE-MULAN).
