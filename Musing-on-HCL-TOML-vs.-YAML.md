OpenControl uses Yaml.  Better than JSON or XML, yes. However, structure and indentation in longish docs can be baffling. 

From: https://github.com/hashicorp/hcl,
> With YAML, we found that beginners had a really hard time determining what the actual structure was, and ended up guessing more often than not whether to use a hyphen, colon, etc. in order to represent some configuration key.

Alternatives to YAML include:

* HCL: https://github.com/hashicorp/hcl, reference implementatino written in Go, so cross-platform, etc.
  * works well with HIL for variable interpolation, e.g. terraform and variables
  * interpolation can be extended, e.g.: https://github.com/hashicorp/terraform/blob/master/config/interpolate_funcs.go#L537 adds `${length("string")}` to HCL via HIL/AST
* TOML: Probably more readable and editable than YAML

