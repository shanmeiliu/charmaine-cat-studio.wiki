That makes it easier.

Since you installed with Homebrew, I would first see what versions are available:

```bash id="gkh1ya"
brew info codex
```

If Homebrew only offers `0.141.0`, I'd switch to the npm version because npm makes pinning versions much easier.

### Remove Homebrew version

```bash id="g4f5nh"
brew uninstall codex
```

Verify:

```bash id="7dwxw4"
which codex
```

Should return nothing.

---

### Clean Codex state

```bash id="rrs0xa"
rm -rf ~/.codex

find ~/Documents -name ".codex" -type d -exec rm -rf {} +
```

---

### Install pinned npm version

```bash id="wq1w5t"
npm install -g @openai/codex@0.140.0
```

Verify:

```bash id="z8vhsx"
codex --version
```

Expected:

```text id="ggjlwm"
codex-cli 0.140.0
```

---

### Re-authenticate

If needed:

```bash id="4m2pme"
codex login
```

---

### Test in an empty folder first

```bash id="1wb3q4"
mkdir -p ~/tmp-codex-test
cd ~/tmp-codex-test
codex
```

If it survives there, then test in:

```bash id="tzv44j"
cd ~/Documents/charmaine-cat-studio
codex
```

---

One more thing: you're on an **Intel Mac** (`MacBookPro` + earlier logs showed macOS 10.15). Most of the reported `SIGTRAP` issues I've seen have been disproportionately affecting Intel Macs. If `0.140.0` is stable, I would stay on that version until a newer release explicitly mentions fixing the crash.

Yep, Homebrew is giving you only `0.141.0`.

Switch to npm pinned version:

```bash
brew uninstall --cask codex

rm -rf ~/.codex
find ~/Documents -name ".codex" -type d -exec rm -rf {} +

npm install -g @openai/codex@0.140.0

which codex
codex --version
```

Expected:

```text
codex-cli 0.140.0
```

Then test:

```bash
mkdir -p ~/tmp-codex-test
cd ~/tmp-codex-test
codex
```

If stable, go back:

```bash
cd ~/Documents/charmaine-cat-studio
codex
```
Nice! 🎉

You're now on:

```text
codex-cli 0.140.0
```

and using the npm version, which means:

* Easier version pinning
* Easier upgrades/downgrades
* Not tied to Homebrew's latest release
* Avoiding the reported 0.141.0 crash path

Before jumping back into `charmaine-cat-studio`, I'd do a quick sanity test:

```bash
mkdir -p ~/tmp-codex-test
cd ~/tmp-codex-test
codex
```

Ask it something trivial:

```text
Create a hello world Go program
```

If that works without crashing, then test in:

```bash
cd ~/Documents/charmaine-cat-studio
codex
```

If it's stable there too, you're good.

---

For the next Charmaine Cat Studio optimization, I'd actually go back to the prompt we were about to do:

```text
Optimize order creation product lookup
```

because it's a perfect example of:

```text
Measure
↓
Find waste
↓
Remove DB round trips
↓
Benchmark again
```

which is exactly the engineering mindset you're building with Catbench.

And now that migrations, caching, indexing, and connection-pool tuning are in place, the next performance gain is much more likely to come from **application logic** than from infrastructure settings.
