# Larger, Key Questions

### Should new assessment artifacts be built with each build and/or deploy of the software?
Currently, we do not update the SSP and other assessment documents with each bug fix, build, or deploy of the information system. Implemented controls, such as content in a log files or the result of OS scan, do not change because the submit button is now green instead of blue.

Yet, it is the case we increasingly run automated tests with each commit. We are likely to run full test suite before deploy. Any change in system is a change in the system. So perhaps it makes sense to more closely tie documentation to the software.

Still is documentation and assessment documentation part of the system, or types of micro services loosely joined to system and free to be maintained and improved independently? But this then begs the question of what is the API to documentation?

The case for assessment artifacts to change rarely comparatively to the source code is that because a System Security Plan is a _plan_ the plan is separate from the _status_ of the plan and should indeed change less frequently. 
