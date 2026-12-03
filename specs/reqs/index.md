# Community Group specification requirements

A Community Group Specification is either:

* A living specification, which changes in place at its address on the web, or
* A snapshot, which does not change at that address after the publication date.

Learn more about the [communication of Community Group specification status](../../about/index.md#communication-of-community-group-specification-status).

## Format requirements for Community Group specifications

A W3C-provided validation tool defines the authoritative source of
format requirements for Community Group specifications.

W3C will only publish (register) a Community Group Specification that satisfies all of the following:

* It is an HTML document (possibly with included images, etc.)
* It passes the validator at the time of registration
* It satisfies the additional requirements listed below

### Authoring tools 

To facilitate the creation of specifications and make it easier to
satisfy these requirements, we strongly recommend the use of
authoring tools commonly used by the W3C community:

* [Respec](https://respec.org/docs/)
* [Bikeshed](https://speced.github.io/bikeshed/)

Each tool supports "living" and "snapshot" profiles for Community
Group specifications. These profiles are designed to make it
straightforward to satisfy the format requirements. Beyond that, the
authoring tools include features generally helpful to specification
editors (e.g., related to definitions, references, examples, and other
common elements of a specification).

Editors may use other means to create HTML Specifications that pass the
validator.

## Additional requirements for Community Group specifications

### Status clarity

* A Specification must not cause confusion about its status, in particular with respect to deliverables published by Working Groups or Interest Groups. For example, Specifications must not suggest that they are standards or on the standards-track.
* To avoid confusion about standardization status, a Community Group Specification must not use a [W3C organization logo](https://www.w3.org/policies/logos/#org-logos) or any logo that could create confusion about the status of the work.
* The specification title must not include the name W3C.

### Copyright statement

* Living specifications must use the boilerplate text (as required by the validator) that refers to the [W3C Community Contributor License Agreement (CLA)](../../about/process/cla/).
* Snapshots must use the boilerplate text (as required by the validator) that refers to the [Final Specification Agreement (FSA)](../../about/process/final/).

The reason is that Community Groups publish snapshots (formerly known
as Final Reports) almost exclusively in order to expand intellectual
property coverage for a Specification.

### Privacy policy

* Specifications must not violate the [W3C Privacy Policy](https://www.w3.org/policies/privacy/). In practical terms, this means not tracking users via a third party system.

### Requirements specific to snapshots

* A version of the Specification must be available in English.
* Snapshots must be published on the W3C web site (which is achieved via [W3C tooling](https://github.com/w3c/cg-reports/)).
* The content of the snapshot at that URL must not change other than for minor editorial changes.

