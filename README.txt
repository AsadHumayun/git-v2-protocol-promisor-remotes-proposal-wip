[WIP] [RFC 1/1] Git v2 Protocol Extension Proposal - Specifying Preferred
Promisor Rmotes Order for Partial Clones

[BEGIN-REMOVE ONCE FINISHED]
> This document has not yet been forwarded to the mailing list and is
currently being worked on.
[END-REMOVE ONCE FINISHED]

> Development of this has NOT begun. I've wanted to get a design agreed upon
> within the Git community and its maintainer before attempting to make any
> progress
> with this as this is an extension to the Git-core protocol.

Background

What are partial clones and why are they beneficial for the Git project?

Partial clones are a feature of the Git project that allow it to function in
repositories where there is not a complete local clone present. This can be 
a massive performance optimisation for repositories that are extremely large
in size, as, for instance, a User may only need to work within a specific
'cone' of the tree.

More documentation on partial clones can be found at [1].

What are promisor remotes?

A promisor remote is a remote that promises to backfill these missing objects
whenever they are required for local operations, either through a fetch or
clone operation. [2]

The Problem

Currently, there is behaviour which allows for something that is referred to as a
partial clone [1]

As Junio C. Hamano <gitster@pobox.com> suggested, there are current known limitations
to this protocol: (taken from [2] (same document as [1] but points to a different section))


...and thus, possible extensions and improvements that could be made to the Git v2
protocol... ("future work" from the same document):

(highly summarised):

- Improve the way to specify the order in which promisor remotes are tried
		Observations:
		  - This should be configurable per remote and per operation (push & fetch)
- Allow pushing to promisor remotes
		- Starting point ideas:
			- What is currently preventing Git from pushing to promisor remotes?
			- What to do we if we are pushing obejcts that are not actually part of the 
				remote that we are pushing to? I suppose in this scenario, we 'backfill'
				these missing objects.
				  - Is this already supported in the Git protocol? What happens if we 
						attempt to push to a remote that does not have all these objects?
						Does Git consider the files on the remote as corruupt and backfill
						as required?

- Allow non-pathname-based filters to make use of packfile bitmaps (when present).
	This was just an omission during the initial implementation.



Future Work
Improve the way to specify the order in which promisor remotes are tried.

For example this could allow specifying explicitly something like: "When fetching
from this remote, I want to use these promisor remotes in this order, though, when
pushing or fetching to that remote, I want to use those promisor remotes in that
order."

Allow pushing to promisor remotes.

The user might want to work in a triangular work flow with multiple promisor
remotes that each have an incomplete view of the repository.


Investigate use of a long-running process to dynamically fetch a series of
objects, such as proposed in [5,6] to reduce process startup and overhead costs.

It would be nice if pack protocol V2 could allow that long-running process to
make a series of requests over a single long-running connection.

Investigate pack protocol V2 to avoid the info/refs broadcast on each connection
with the server to dynamically fetch missing objects.

Investigate the need to handle loose promisor objects.

Objects in promisor packfiles are allowed to reference missing objects that can
be dynamically fetched from the server. An assumption was made that loose objects
are only created locally and therefore should not reference a missing object.
We may need to revisit that assumption if, for example, we dynamically fetch a
missing tree and store it as a loose object rather than a single object packfile.

This does not necessarily mean we need to mark loose objects as promisor; it
may be sufficient to relax the object lookup or is-promisor functions.

...which this proposal aims to address.

Proposal

Questions that I need to answer:

How would this look like in the config file?
- Show what the current configuration looks like for partial clones.
- Show the current commands that are used to update config keys for such
repositories.
- Show what commands could be used in the future to update these config
values? Is this something that we want the client to be able to edit?
- Do we want a 'ignoreServerAdvertisedPromisorRemotesOrder'-adjacent 
property to be specifiable in git config to prevent such functionality
entirely?



What format would the server specify the desired order for the promisor remotes in 


References:
				[1]: https://git-scm.com/docs/partial-clone
				[2]: https://git-scm.com/docs/partial-clone#_current_limitations
				[3]: https://git-scm.com/docs/partial-clone#_future_work

Cc.: [todo: look at git blame/log info and find potential reviewers/etc for suggestions to request for review, include Junio]

Signed-off-by: Asad Humayun <105254706+AsadHumayun@users.noreply.github.com>
