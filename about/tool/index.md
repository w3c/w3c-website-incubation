---
toc: true
---

# Community Group tools and infrastructure

W3C makes available a certain number of tools for Community Groups. Community Groups are not obligated to use these tools, for instance, if participants have infrastructure they prefer on another site. However, there are requirements of the process for these groups to archive exchanges.

Tools and services available by default and linked from the group’s tools menu:

- Blog (with RSS feeds)
- [Mailing lists](https://www.w3.org/email/). See list explanations below
- IRC (with access to IRC tools for meeting management)

Tools available with W3C staff approval as documented below:

- Creation of GitHub repositories in the [w3c-cg GitHub organization](https://github.com/w3c-cg/)

The same username and password provides access to all of the tools. However, some tools have their own login procedures and may use cookies (blog, wiki).

Below we provide more details on specific tools. If you spot a bug, please [contact the W3C staff](../index.md#contact).

## Registering tools for your group
<a id="tool-registration"></a>

To help your community find tools used by the group, Chairs should [contact the W3C staff](../index.md#contact) who will link to them from the W3C-provided group pages. Please send W3C staff links to:

- Social media
- Discord
- GitHub repos (whether or not managed by W3C)
- Any additional tools.

A group may use more than one tool for a given type (e.g., two GitHub repositories).

## Nominating Chairs
<a id="choose-chair"></a>

Groups nominate their own Chairs and choose their own process for doing so. For an example of a process for choosing group Chairs, see the [Chair selection portion of the CG charter template](https://github.com/w3c/cg-charter/blob/gh-pages/CGCharter.md#chair-selection).

The administrative interface for identifying the group's chosen Chair(s) is the group's participants page. Only participants (and W3C staff) have access to the administrative interface and they must be logged in to view and use it.

The administrative interface works as follows:

- When no Chairs have been identified, anyone in the group may select one or more Chairs by checking boxes next to the name(s) on the participants page. The selected person(s) will immediately be labeled as Chair(s).
- When one or more Chairs have been identified, only the Chair(s) themselves see the checkboxes. Only Chairs may add or remove Chairs. Chairs may remove themselves.
- W3C Staff have access to the administration interface whether or not they are participants in the group.

When done with selection, press the "Propose Selected" button at the bottom of the page.

**Note:** New chairs are asked to review [Chair training materials](../good-practice/#get-chair-training).

## WordPress Blog
<a id="blog"></a>

**Note**: As of the end of 2026, W3C is investigating ending support for WordPress for Community Groups.

Each group's home page news is managed via a [WordPress](https://wordpress.com) blog. Any group participant may write new entries but only chairs can publish them. Blog posts are automatically posted to the group's public mailing list. In addition, the group may aggregate external feeds (e.g., twitter or identity) into the group's blog stream. This is done via the WordPress dashboard by an administrator (a member of the W3C Team); please contact the Systems Team if you wish to integrate external feeds into your group's news stream.

Some of the plugins available by default via the blog include:

- Categorization and display of posts by category
- Syntax highlighting ([plugin home](https://wordpress.org/plugins/syntaxhighlighter/))

To log in (and post to the blog), use the standard WordPress user interface at the top of the group's home page. This provides access to a user dashboard from one which can create new blog posts, pages, events, etc. **Note:** If you are already logged in to the Community Group site and then join a group, you may have to log out and log back in for the system to know you are a participant authorized to post to the blog.

### Adding a page to your site

Group chairs can add "WordPress pages" to the group's site:

- On the dashboard under Pages select "Add new" (Or "pages" to edit an existing one.
- Under Page Attributes, for Template choose "Three column (lhs+main+rhs)" and then click Update.
- To disallow comments, you need to uncheck "Allow comments" which seems only to be available from the "Quick Edit" way to edit an existing page.

### Showing an excerpt rather than full post on group home page

By default, we have configured the system to show the entirety of each recent blog post on the group's home page. You can choose to display only a portion of your post, and you can choose where to cut off the display. To do so, insert a "more tag" using the proper icon in the toolbar or pressing Alt-Shift-T. The homepage will then display only what's before this tag.

### Modifying the blog layout
<a id="modify-home-page"></a>

Although it is not possible to change or restyle the overall structure of a Community Group home page, you may request that links be added to the page by [contacting W3C staff](../index.md#contact) In particular, you are strongly encouraged to link to GitHub repos and other tools used by a group. W3C uses tooling to gauge group activity via these tools.


## Mailing lists
<a id="lists"></a>

Each group has two mailing lists by default, one public and one non-public. Community Groups must use the public list for communications *except* for administrative matters such as exchanging personal information. 

Participants are automatically subscribed to these lists when they join the group, and unsubscribed when they leave the group.

The lists are intended to be used as follows for a group with the shortname "mygroup":

- **public-mygroup@w3.org**: Readable and writable by anyone. For group communications with the general public or other groups. Anyone may subscribe to this list, even without joining the group. Those who join the group are subscribed automatically.
- **internal-mygroup@w3.org**: Readable by group participants, W3C Members, and W3C staff. Community Groups must only use this list for administrative matters. 

**Note**: In the past we created two additional lists for each group named public-mygroup-contrib and internal-mygroup-contrib, to record contributions to Specifications governed by the [W3C Community Contributor License Agreement (CLA)](../process/cla/), but we have discontinued those lists.

### Requests for additional mailing lists

If a group wishes to use additional mailing lists (e.g., one for a task force), please send a request to sysreq@w3.org.

## GitHub
<a id="github"></a>

A Community Group may request that W3C create GitHub repositories for it. As of May 2022, all new Community Group repos are created in the [w3c-cg GitHub organization](https://github.com/w3c-cg).

Repos are created for groups as follows:

- The CG Chair, in a [request to W3C staff](../index.md#contact), identifies the associated CG and provides a shortname for the repo.
- The Community Development Lead is responsible for approving these requests. This includes validating names (to ensure relevance, avoid duplication, etc.).
- If the repo is to be used for specifications, the Community Development Lead uses the [repository manager](https://labs.w3.org/repo-manager/) to (1) add the CG to the manager and (2) create the repo.
- The Community Development Lead grants maintainer rights to the CG Chairs on the newly created repo.

If the CG prefers to use its own GitHub organization, they can (and should) enable the IPR checker on that organization. The organization admin will need to import the relevant repos through the [repository manager UI](https://labs.w3.org/repo-manager/repo/import) since elevated privileges are needed to add the relevant webhooks.

There are pros and cons to a CG using its own organization:

Pros:

- complete and autonomous control on governance (incl creating new repos, distributing repo permissions, installing GitHub apps
- cohesive set of repos that can be managed together (e.g. your Project Dashboard example)

Cons:

- no automatic or systematic inclusion in the W3C GitHub backup system
- no institutional fallback path (e.g., if all owners/admin become unavailable/unresponsive)
- in general, more admin tasks for the GitHub owners

Some of the cons may be mitigated by adding "w3cbot" as an owner of the organization.

W3C uses the "w3c/cg-reports" repo to manage publication of snapshot Specifications (formerly called "Final Reports"). For more detail, see [information about using GitHub to publish snapshots](https://github.com/w3c/cg-reports/#usage).

More general information about W3C's use of GitHub, including good practices for specification development can be found in the resource [W3C on GitHub](https://www.w3.org/guide/github/).

## Internet Relay Chat (IRC)
<a id="irc"></a>

At their creation, a group may create a chat channel on irc.w3.org:6667. To include a link to that chat channel (or any other chat service available via a URI) in the group's tools menu, please [register the tool](#tool-registration).

In addition to the numerous IRC clients available, W3C offers a [web-based client](https://webirc.w3.org/) for joining IRC discussion.

We have some IRC bots that are useful for groups; follow links for documentation:

- [RRSAgent](https://www.w3.org/guide/meetings/rrsagent), for saving an IRC session to w3.org. Note: you need to set the visibility ("ACLs") of the minutes. From IRC you may do so with "RRSagent, set logs shortname-public" where shortname is the group's shortname. This makes the minutes group-writable (for later editing) and publicly readable. 
- [Zakim](https://www.w3.org/guide/meetings/zakim) for agenda management
- [Quick start guide](https://w3c.github.io/scribe2/scribedoc.html) for setting up tools for managing an agenda, generating minutes, and updating issues lists.
- [Scribe 101](https://www.w3.org/2008/04/scribe.html): Taking meeting minutes using W3C IRC tools.

## Impact of archiving a group on its tools

See the [impact of archiving a Community Group](../good-practice/#impact-of-archiving-a-group).
