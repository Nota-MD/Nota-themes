# Rolling releases

Theme packages use rolling GitHub Releases identified by their release date
and that day's sequence number:

```text
update-20270101-1
```

Individual interface and document theme packages continue to use their own
semantic versions.

Only packages whose semantic version changed are rebuilt and uploaded to the
new Release. Unchanged package entries in `latest.json` keep their previous
`url` and `sha256`, even when that URL points to an older Release.

Release requirements:

- old Release assets are immutable;
- only changed package archives are uploaded;
- `latest.json` is the only rolling pointer;
- the Release must become GitHub's latest release;
- release notes list changed packages and inherited packages separately;
- unchanged theme IDs must retain their existing archive URL and checksum;
- repeated releases on one date use `update-YYYYMMDD-2`, then `-3`; the first
  release is `-1`.
