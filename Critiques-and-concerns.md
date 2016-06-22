From https://github.com/opencontrol/compliance-masonry/issues/2
- "The term 'control' seems to get used to refer to both AC-2 and UAA."
  - abstract (AC-2)
  - instance (UAA)
- "The expectation is that AC-2 will be referenced in a satisfies: field in as many controls in as many of those files as necessary, but get collated together in various forms of AC-2-centered output."
  - "where there is real repetition, I think that the source layer would help distinguish why something is listed twice."
  - _PeterB: I think the source layer is currently buried..._
- Noah writes his goal is "creating data structures that enable us to create continuous monitoring platforms"


From https://github.com/opencontrol/compliance-masonry/issues/103: How can we maximize reusability of compliance information?
- Geramirez suggests an `init` method
- seems like most of this is incorporated into current compliance-masonry....

From some comments in Slack:


There's substantial mismatch between the opencontrol schema, https://github.com/opencontrol/schemas/blob/master/README.md or https://github.com/opencontrol/schemas#standards-documentation where standards are
```standards:
  C-2:
    name: User Access
    description: There is an affordance for managing access by...
```
versus the implementation in compliance masonry where the fields for standards are only `family` and `name`
as at https://github.com/opencontrol/compliance-masonry/blob/master/models/standards.go#L14-L24 -- where there's no `description` field after all.