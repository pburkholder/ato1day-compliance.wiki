# Context

To operate an federal computer system in a public cloud you must obtain an Authority to Operate (ATO).  The ATO is granted by (tktk) based on the submission of a verifiable System Security Plan (SSP). 

One way of building an SSP is to start from the SSP template here: https://www.fedramp.gov/resources/templates-3/ and fill in the blanks in them _empty_ 444 page MS word doc. That is tedious and error-prone, and the approval process would then need to consider each element of the plan as a novel approach. You'd then be waiting a long time to move forward.

The _right way_ to obtain an ATO is to reuse well-known components _and_ to consume the Security Plan documentation that's associated with that component.  That is the intent of the schema at OpenControl (http://opencontrol.xyz) and the associated tools such as Compliance-Masonry (https://github.com/opencontrol/compliance-masonry).

# Rationale

Getting started with OpenControl and Compliance-Masonry is daunting. This project demonstrates getting started with a very simple example project. The intent is for you to use this as a template for generating your own SSP and obtaining an ATO as soon as practical because you are re-using well-known components.

# Example SSP: [Freedonia](https://github.com/pburkholder/ato1day-compliance/tree/master/freedonia)


