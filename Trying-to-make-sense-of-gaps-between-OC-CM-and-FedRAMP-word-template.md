Let's take AU-1 as an example:

### From http://800-53.govready.com/control?id=AU-1:

```
Control Description

The organization General Federal Agency:

a. Develops, documents, and disseminates to [Assignment: organization-defined personnel or roles]:

    AU-1a.1. An audit and accountability policy that addresses purpose, scope, roles, responsibilities, management commitment, coordination among organizational entities, and compliance; and

    AU-1a.2. Procedures to facilitate the implementation of the audit and accountability policy and associated audit and accountability controls; and

b. Reviews and updates the current:

    AU-1b.1. Audit and accountability policy [Assignment: organization-defined frequency]; and

    AU-1b.2. Audit and accountability procedures [Assignment: organization-defined frequency].

```

### From FedRAMP word template:

```
The organization:
(a)	Develops, documents, and disseminates to [Assignment: organization-defined personnel or roles]:
(1)	An audit and accountability policy that addresses purpose, scope, roles, responsibilities, management commitment, coordination among organizational entities, and compliance; and
(2)	Procedures to facilitate the implementation of the audit and accountability policy and associated audit and accountability controls; and
(b)	Reviews and updates the current:
(1)	Audit and accountability policy [FedRAMP Assignment: at every 3 years]; and
(2)	Audit and accountability procedures [FedRAMP Assignment: at least annually].
```

and the **Control Summary Information** has blocks for:
* Parameter AU-1(a):
* Parameter AU-1(b)(1):
* Parameter AU-1(b)(2):


Note: The parameters are what go in the brackets \[\] above:  E.g.:
* Parameter AU-1(a): anyone with commit access or with the word "Sparkly" in their title

Note: The FedRAMP Word template has guidance that isn't at NVD/Govready, such as for AU-2 

> **AU-2 Additional FedRAMP Requirements and Guidance: Requirement:** Coordination between service provider and consumer shall be documented and accepted by the JAB/AO.

or for AU-2(3):

> **AU-2 (3) Additional FedRAMP Requirements and Guidance: Guidance:** Annually or whenever changes in the threat environment are communicated to the service provider by the JAB/AO.

(which is pretty close to the default wording for Parameter AU-2(3)

The FedRAMP checklist for _Control Origins_ includes as a final line: __ Inherited from pre-existing FedRAMP Authorization for (Click here to enter text.) , (Date of Authorization) 

### NVD: https://web.nvd.nist.gov/view/800-53/Rev4/control?controlName=AU-1

(same as the GovReady stuff above)

### Current state of OC/CM

- No parameter substitution
- No Responsible Role
- No substitution into control_orogin/inherited