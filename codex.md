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
