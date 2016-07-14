The characteristics I would like to see in a SSP generation system include:

- composability
- reusability
- verifiability
- query-able: Able to emit specific sections, or emit report in docx, pdf or website

As I ponder whether OpenControl YAML + Masonry will embrace these characteristics I have to think about how a Chef-like approach would work.

That is, instead of cookbooks, we'd have 'binders' and instead of recipes, 'pages'

- freedonia-binders
  - metadata.rb references the other binders to include
    - aws-binder: covers AWS controls
    - papertrail-binder: covers SaaS logging
    - org-policy-binder: Only references the written plans, like an IR plan, etc.
  - pages/default.rb:
  
```ruby
# pages/default.rb

include_binder 'aws-binder::default'    
# or
include_binder 'aws-binder::vpc'

# a generic component resource

component 'nginx' do
  control_key AU-1
  covered_by []
  implementation_status 'complete'
  narrative <<-END
        This text describes how our organization is meeting the requirements for the
        Audit policy, and also references a more complete description at ./AU_policy/README.md
        Since the AU-1 `control` is to document and disseminate a policy on Audit and Accountability, then
        this narrative suffices to provide that control. A verification step could be something
        that checks that the referenced policy is no more than 365 days old.
        END
  standard_key FRIST-800-53
end
```

In Chef, resource names are unique, but that needn't be the case for our Ruby DSL
The above example assumes only one control_key for the component

Chef does let you extend the DSL with custom resources. 
The actions might be: :describe, :verify, :emit

Chef features to consider emulating:
- policyfile hashes for uniqueness
- a supermarket of binders
- syntax checking
- local customization via
  - attributes (ugly, hard to track)
  - resource properties
  



