# Dokima

An open-source, lightweight assistant for analysing experimental lab data. The AI model reads files,
plans, asks and explains; **validated plugins do the maths**. Every number shows where it came from, and
the raw data is never written.

The name comes from the Greek *δοκιμή*, "test, proof".

## Status
**Early design stage: there is no working software yet.** Start with [docs/design.md](docs/design.md) and
[docs/plugin-spec.md](docs/plugin-spec.md). We are not taking issues or contributions yet; that opens with
the first milestone.

## Important
Dokima is not certified or accredited for any testing standard. Check every result before you rely on it,
and follow your lab's own quality procedures. See the [licence](LICENSE): the software comes with no warranty.

## Built on
A thin fork of [pi](https://github.com/earendil-works/pi) (MIT), kept close to upstream.

## AI assistance
Claude (Anthropic) is used as an assistant for research, design drafting and code. The ideas, decisions
and conclusions are the maintainers'; every result is run and checked before it is committed.

## Licence
[MIT](LICENSE). Plugins that depend on GPL-licensed readers are published as separate packages.
