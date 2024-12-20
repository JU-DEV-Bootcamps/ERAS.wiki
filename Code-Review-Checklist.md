As part of the code review process there are some points that the code has to cover, we have the next aspects to take into account:
* **Requirements**
> - [ ] Have the requirements been met?
> - [ ] Have stakeholder(s) approved the change?
* Code Formating
> - [ ] Is the code formatted correctly?
> - [ ] Unecessary whitespace removed?
* **Best Practices**
> - [ ] Follow Single Responsibility principle?
> - [ ] Are different errors handled correctly?
> - [ ] Are errors and warnings logged?
> - [ ] Magic values avoided?
> - [ ] No unnecessary comments?
> - [ ] Minimal nesting used?
* **Maintainability**
> - [ ] Is the code easy to read?
> - [ ] Is the code not repeated (DRY Principle)?
> - [ ] Is the code method/class not too long?
* **Performance**
> - [ ] Is the code performance acceptable?
* **Architecture**
> - [ ] Is it secure/free from risk?
> - [ ] Are separations of concerned followed?
> - [ ] Relevant Parameters are configurable?
> - [ ] Feature switched if necessary?
* **Testing**
> - [ ] Do unit tests pass?
> - [ ] Do manual test plans pass?
> - [ ] Has been peer review tested?
> - [ ] Have edge cases been tested?
> - [ ] Are invalid inputs validated?
> - [ ] Are inputs sanitised?
* **Documentation**
> - [ ] Is there sufficient documentation?
> - [ ] Is the ReadMe.md file up to date?
* **Other**
> - [ ] Has the release been annotated (GA etc)?

# **Proposal**
As a proposal I think the checklist for Code Review should be the next:
- [ ] Have the requirements been met?
- [ ] Is the code easy to read?
- [ ] Do unit tests pass?
- [ ] Is the code formatted correctly?
**If the code complies with all the points, it is considered valid.**