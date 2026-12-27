# Open Self-Hosted Server Protocols

Open protocols for servers that people host themselves. Each one is a
specification any server can implement, whatever it is written in, so
that servers from different projects work together, with no central
service between them. A protocol here belongs to no server, and
implementing it needs no permission.

Media servers are the first field, not the only one.

## The protocols

- **[MSFP](https://github.com/oshsp/msfp-spec), the Media Server
  Federation Protocol.** Media servers share their libraries with each
  other: people on one server browse and play the titles another server
  holds, through their own server, with their own account. Two operators
  pair their servers by hand, or friends' servers pair through a group
  they joined with one code each, and each server trusts only the
  servers it paired with.
- **[OMLP](https://github.com/oshsp/omlp), the Open Media Library
  Protocol.** A language for media: what a title is, what a copy of it
  is, and how a caller lists them, asks to play one, fetches it and
  reports on the playback. MSFP carries it between servers; a product's
  own API can carry it between its players and its server.

Both are at version 0, drafts until version 1. Each comes with test
vectors and conformance checks.

## Engines

The engines speak MSFP and the OMLP it carries; a server adds its own
storage, catalog and media.

- [msfp-go](https://github.com/oshsp/msfp-go), for Go.
- [msfp-dotnet](https://github.com/oshsp/msfp-dotnet), for .NET (NuGet:
  Msfp.Engine, Msfp.Protocol and Msfp.Describe).

## Implementations

- [Overfin](https://github.com/Overfin/server) (Go)
- [jellyfin-plugin-msfp](https://github.com/C0PT3R/jellyfin-plugin-msfp),
  a Jellyfin plugin (C#)

Questions and gaps in a specification are welcome as issues on its
repository: [msfp-spec](https://github.com/oshsp/msfp-spec/issues) or
[omlp](https://github.com/oshsp/omlp/issues).

## How it's made

The protocols' maintainer defines their design, security model and rules,
and retains authority over design decisions. Claude (Anthropic's AI)
writes most of the specifications and code within those rules. Claude's
commits carry a `Co-Authored-By: Claude` trailer. The protocols haven't
had an independent security review yet.

The specifications are under CC BY 4.0, the test vectors under CC0 and
the conformance checks under MIT.
