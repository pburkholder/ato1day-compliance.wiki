# Larger, Key Questions

### 1. Should new assessment artifacts be built with each build and/or deploy of the software?

Currently, we do not update the SSP and other assessment documents with each bug fix, build, or deploy of the information system. Implemented controls, such as content in a log files or the result of OS scan, do not change because the submit button is now green instead of blue. Yet, it is the case we increasingly run automated tests with each commit. We are likely to run full test suite before deploy. Any change in system is a change in the system. So perhaps it makes sense to more closely tie documentation to the software. Still is documentation and assessment documentation part of the system, or types of micro services loosely joined to system and free to be maintained and improved independently? But this then begs the question of what is the API to documentation? The case for assessment artifacts to change rarely comparatively to the source code is that because a System Security Plan is a _plan_ the plan is separate from the _status_ of the plan and should indeed change less frequently. 

### 2. Is it possible to have re-usable control documentation outside of a single organization?

As of July 2016, the re-usability of 18F's OpenControl information for Cloud Foundry is limited to copy, paste, and edit. The content routinely mingles 18F context with Cloud Foundry. But perhaps this is unavoidable? Perhaps the best we can do is to create re-usability only with an organization?

### 3. Will confidentiality and copyright kill the potential for compliance at velocity?
It is currently unclear where the confidentiality associated with FedRAMP assessment packages begins and ends. Is it confidential that a given platform implements these 50 controls and not these 51 controls? Is it proprietary that a control is not mentioned? Is it confidential how the control is implemented in general or only in specific? Is the URL to the document proprietary? What information from the FedRAMP package am I allowed to share in documents within my organization? Between my organization and my independent auditor? With my external vendors?