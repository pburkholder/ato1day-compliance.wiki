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


From: https://github.com/18F/compliance-toolkit/issues/25 "As a user, I should be able to easily edit my narrative text in the component.yaml"  Narratives for example from AU-2 have gone from this:
```
 narrative: "#### b  \nAudit logs will be made available to organizations for mutual\
    \ support in response to security breaches, system and user access, incident reporting....\
    \ to SIEM and log analysis systems from its  audit logging and metrics tools for\
    \ the Cloud.Gov platform and virtual infrastructure as needed.\n  \n#### c  \n\
    18F retains audit logs according to NARA retention standards to provide support\
```
to
```
 narrative:
    - key: a
      text: |
         The 18F Program Office develops, documents, and disseminates to all 18F staff,
         The 18F Audit and Accountability Policy which  addresses purpose, scope, roles, ...
         that is accessible to all 18F staff.
    - key: b
      text: |
         The 18F Program Office will review and update the current 18F Audit control policy
         at least every 3 years and any documented audit procedures at least annually.
```
but the a, b, c sections are un-annotated and don't provide links back to the origin .yaml file.

### From some comments in Slack:

**1**: https://github.com/opencontrol/schemas/issues/12: 
> There's substantial mismatch between the opencontrol schema, https://github.com/opencontrol/schemas/blob/master/README.md or https://github.com/opencontrol/schemas#standards-documentation where standards are
```standards:
  C-2:
    name: User Access
    description: There is an affordance for managing access by...
```
> versus the implementation in compliance masonry where the fields for standards are only `family` and `name`
> as at https://github.com/opencontrol/compliance-masonry/blob/master/models/standards.go#L14-L24 -- where there's no `description` field after all.

Others which aren't yet associated with issues:
* 18F seems to creep into upstream components. E.g. https://github.com/opencontrol/cf-compliance/search?utf8=%E2%9C%93&q=18F shows all the place 18F is used in `cf-compliance`  It would be cool if substitution could be used here based on buiding out CF from Terraform and whatever.  Extra cool would be to write `inspec-cf` to do verifications.
* opencontrol/schema probably needs an RFC process. 
* compliance-masonry output is pretty sparse since sections only have NIST titles and no context.  Sections add `a`, `b`, `c` without subheadings
* components vs systems
* Mapping from final product output, say a webpage or PDF, is pretty hard to map back to the original input. That is some section of AC-7 is wrong, how do you find the code that gets corrected?
  * components should not have to be named `My_component/component.yaml`    That's less useful than `My_component.yaml` or better yet, `My_component/AC.yaml` and `My_component/SC.yaml`
* compliance-masonry needs to keep local components in sync with upstream repositories.  Does `get` necessarily fetch new/updated content, and overwrite local modifications?
* most examples of compliance-masonary are pulling directly from `master`. Upstream projects should publish artifacts, or at the very least use signed Git tags and pull from those 
* `implementation_status` seems to be part of schema and CM code, but not Control Origination (e.g. Inherited from pre-existing Provisional Authorization).
  * *correction* `control_origin` is indeed part of the kwalified schema
  


**4**: 
