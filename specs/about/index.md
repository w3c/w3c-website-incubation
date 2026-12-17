# About Community Group specifications

Developers, implementers, and other direct users of a Community Group Specification generally want to understand its status and find answers to questions such as:

* Is the definition of this technology stable?
* How interoperably has it been implemented?
* Are people adopting this technology?
* What processes and policies were used to govern the development of the technology, and what commitments have been made?

The following sections are designed to inform decisions about whether to
implement, adopt, or refer to a Community Group Specification.

We welcome review and experimentation with Community Group Specifications, but please remember: <strong>Community Group specifications represent community-driven incubation. They are not W3C standards and are not endorsed by W3C.</strong> 

See also: 

* A [comparison of standardization and incubation programs](../../about/compare/).
* Guidance for Chairs and Editors on the [management of Community Group specifications](../management/) including tooling and publishing.

## Communication of Community Group specification status

### Living specifications and snapshots
<a id="living-v-snapshot"></a>

A Community Group Specification is either:

* A <a id="living">living specification</a>, which changes in place at its address on the web, or
* A <a id="snapshot">snapshot</a>, which does not change at that address after the publication date.

Developers generally prefer living specifications so that implementers
and adopters always find up-to-date information at the same link.

However, in some situations (typically related to intellectual
property or references from other specifications), a group may create
a snapshot of a specification to provide assurances to the community
that the content at that URL will not change after its publication
date.

After it has been published, a snapshot does not communicate a group's
ongoing activity related to that technology. Readers should refer to
the living specification to understand current activity (or lack of activity).

When W3C Groups and other standards bodies want to refer to specifications, they should consider the stability, associated patent commitments, level of endorsement, and overall quality of the referenced specification. **Note**: The [W3C Normative References policy](https://www.w3.org/guide/process/tilt/normative-references.html) governs references from Recommendation Track Documents, including references to Community Group Specifications.

### Group activity signals
<a id="activity-signals"></a>

Each living specification includes a signal about the Community
Group's level of activity.

<dl>
<dt id="draft">Draft</dt>
<dd>A W3C Community Group is currently working on the specification.</dd>
<dt id="unmaintained">Unmaintained</dt>
<dd>No W3C Community Group is currently working on the specification and W3C is not aware that the specification is under development elsewhere. Some status signals in an unmaintained specification are likely to be stable. However, as of 2026 W3C is working on specification designs so that readers can find up-to-date status information in the specification.</dd>
<dt id="transferred">Transferred</dt>
<dd>No W3C Community Group is currently working on the specification and it has been transferred elsewhere for more development or standardization. The status section should provide information about the transfer. That information will generally grow stale over time, but will continue to provide historical context.</dd>
</dl>

#### Use case: Specification transferred and Community Group continues work

If a Community Group wishes to transfer a Specification from a particular moment in time to a group for standardization, it should create a snapshot of what was transferred.

If the Community Group plans no further work on the technology, it should indicate that the Specification has been <b>Transferred</b>.

If the Community Group plans to continue work on the technology, then the Specification should remain a <b>Draft</b>. The status section should describe the landscape, for example: provide the date that a snapshot was transferred to another group, what the Community Groups plans are to continue development of the technology, and a clear statement about the relationship of that work to standardization activities.

### Progress towards standardization
<a id="progress-bar"></a>

Living specification drafts include the following states in a progress bar:

<dl>
<dt id="early-idea">Early idea</dt>
<dd>There are no known implementations. It may be too soon for adopters to experiment given lack of implementation.</dd>
<dt id="implementer-experimentation">Implementer experimentation</dt>
<dd>One of the following signals is available: experimental implementation, intent to prototype, or origin trial. There is enough implementation to support some experimentation, which should be reported to the group to help improve the technology.</dd>
<dt id="partial-availability">Partial availability</dt>
<dd>At least one implementation is shipping. There is now a shipping implementation, so experimentation is encouraged, but the technology should be used with caution for broad deployment given limited availability.</dd>
<dt id="standardization-started">Standardization started</dt>
<dd>This means that some or all of this specification is now undergoing standardization (e.g., in a [W3C Working Group](https://www.w3.org/groups/wg/)). Experimentation is encouraged and interoperability will increase as standardization proceeds. </dd>
</dl>

### Editors drafts

Groups handle proposals to change specifications in different ways. 

In some cases a group may merge a proposal (e.g., via GitHub pull requests) only after group decision to do so. 

In other cases, the Editor might work on a publicly available “Editor’s Draft.” Editor’s Drafts have no formal standing in any W3C process. From time to time the group may approve the Editor’s Draft and the content is published as a group draft.

### Additional status signals

Community Group specifications include additional [metadata](https://github.com/w3c/cg-spec-metadata/blob/main/metadata.md) in "usage guidance" tables to help inform decisions to implement, adopt, or refer to specifications.
