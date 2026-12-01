# KLang compiler

`klang-browser.py` is an unmodified, self-contained copy of the compiler used by
the CS 150 KLang Web IDE. It is bundled so this project's tests can run locally
without the browser bridge's 1 MiB message limit.

This setup comes from
[meezlung/minits-project1](https://github.com/meezlung/minits-project1/tree/main/tools/klang).
The compiler is byte-for-byte identical to that repository's
[compiler file](https://github.com/meezlung/minits-project1/blob/main/tools/klang/klang-browser.py)
and the [official compiler artifact](https://klang.upd-dcs.work/klang/klang-browser.py).

| Property | Value |
| --- | --- |
| KLang version | `12.0.0` |
| KLang commit | `f032243eb13e2a41c51cccdda408dc1445a2da90` |
| Size | 443,739 bytes |
| SHA-256 | `59e51c966735aada08c67b492dc71ab7990b035c2d7a4218a5c7ac9e67b530fc` |
| Git blob SHA | `a9cd942017d394e00bb6f67764d3afb19e80d4b4` |

The SHA-256 and size were verified against the
[official manifest](https://klang.upd-dcs.work/klang/manifest.json). The Git blob
SHA was verified against the linked GitHub file.

Requires Python 3.12 or newer and no third-party packages. Run from the project
root so the `.kl` include paths resolve:

```sh
python3 -I tools/klang/klang-browser.py --run -d pure-hm tests.kl
```

Each test prints PASS or FAIL, followed by a summary. A failed test returns a
nonzero exit status. This command uses the local compiler directly and does not
send the project source through the browser bridge.

The compiler also supports `--emit-ir`, `--emit-ir=typed`, `--emit-ir=spans`, and
`-o FILE`. Leave out `--run` to compile without executing.

Verify the bundled file on macOS with:

```sh
shasum -a 256 tools/klang/klang-browser.py
```

When updating KLang, replace the generated compiler with the official artifact,
verify it against the official manifest, and update the provenance table above.
