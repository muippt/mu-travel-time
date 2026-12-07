# Contributing to mu-travel-time

Thanks for your interest in improving this Skill!

## Ways to contribute

- **Bug reports & feature ideas** — open an issue with a clear description: what you expected, what happened, and the destination/scenario you were planning.
- **Destination spot-checks** — if you spot stale or wrong data in a generated itinerary (opening hours, prices, photo spots), share the correct facts with a source link.
- **Design-token fixes** — the 74 brand token sets under `references/design-systems/` are ported from [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md); upstream improvements should be proposed there first.
- **Translation & copy improvements** — README, README_CN, and the Landing Page must stay consistent across all three surfaces; if you change one, check the other two.

## Ground rules

1. **No invented data.** Travel content must come from live search or configured APIs (Meituan Travel / AMap). Anything unverifiable must be labeled "Unverified" — never fabricated.
2. **Keep the pipeline honest.** Draft first, design before code, at most two automatic revision rounds. Don't weaken the IRON LAWs in SKILL.md.
3. **Single-file HTML output.** The generated travel itinerary webpage must remain one self-contained HTML file with inline CSS/JS and zero external dependencies.
4. **Security.** Never commit API keys or tokens. Credentials belong in environment variables (`MEITUAN_HT_TOKEN`, `AMAP_KEY`), not in code or docs.

## Pull requests

1. Fork → branch (`feature/xxx` or `fix/xxx`) → commit.
2. Keep changes minimal and focused; one topic per PR.
3. For SKILL.md changes, run a self-review against the Anti-Slop checklist if your change affects the web-generation stage.
4. PRs altering the itinerary template must preserve the "photography tips merged into attraction entries" rule — no standalone photography chapters.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE) of this repository.
