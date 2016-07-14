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


# Narrative 

## FedRAMP

The FedRAMP word template has 12 sections before event getting to all the 'Minimum Security Controls':

```
1	Information System Name/Title	1
2	Information System Categorization	1
2.1	Information Types	2
2.2	Security Objectives Categorization (FIPS 199)	3
2.3	E-Authentication Determination	4
3	Information System Owner	5
4	Authorizing Official	5
5	Other Designated Contacts	6
6	Assignment of Security Responsibility	7
7	Information System Operational Status	7
8	Information System Type	8
8.1	Cloud Service Models	8
8.2	Cloud Deployment Models	9
8.3	Leveraged Authorizations	10
9	General System Description	10
9.1	System Function or Purpose	10
9.2	Information System Components and Boundaries	10
9.3	Types of Users	11
9.4	Network Architecture	12
10	System Environment	13
10.1	Hardware Inventory	13
10.2	Software Inventory	13
10.3	Network Inventory	13
10.4	Data Flow	14
10.5	Ports, Protocols and Services	14
11	System Interconnections	16
12	Laws, Regulations, Standards, and Guidance	17
12.1	Applicable Laws and Regulations	17
12.2	APPLICABLE STANDARDS AND GUIDANCE	17
```

and then has the following appendices:

```
14	Acronyms	281
15	Attachments	284
15.1	ATTACHMENT 1 - Information Security Policies and Procedures	285
15.2	ATTACHMENT 2 - User Guide	287
15.3	ATTACHMENT 3 – E-Authentication	288
15.4	ATTACHMENT 4 – PTA / PIA	289
15.5	ATTACHMENT 5 - Rules of Behavior	290
15.6	ATTACHMENT 6 – Information System Contingency Plan	291
15.7	ATTACHMENT 7 - Configuration Management Plan	292
15.8	ATTACHMENT 8 - Incident Response Plan	293
15.9	ATTACHMENT 9 - CIS Report and Worksheet	294
15.10	ATTACHMENT 10 - FIPS 199	295
15.11	ATTACHMENT 11 - Separation of Duties Matrix	296
15.12	ATTACHMENT 12 – FedRAMP Laws and Regulations	297
  FedRAMP Applicable Laws	297
  FedRAMP Applicable Standards and Guidance	300
15.13	ATTACHMENT 13 – FedRAMP Inventory Workbook	304
```

For future reference, Python's `docx` looks to be much richer than anything on the Ruby side.

### Compare to component.yaml:

https://github.com/opencontrol/compliance-masonry/blob/master/fixtures/component_fixtures/v3_0_0/EC2/component.yaml