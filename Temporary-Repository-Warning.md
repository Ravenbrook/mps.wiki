mps-temporary is a *temporary repository* and may be deleted or renamed mid-2013.  Furthermore, all commits may be rehashed.  Beware of this before forking.

Why?  The master copy of the MPS is in Ravenbrook's Perforce repository.  We are (ab)using `Perforce Git Fusion <http://www.perforce.com/product/components/git-fusion>`_ to mirror this to GitHub.  However the current version (2012.2) is not intended to create or maintain permanent Git repos, and does not support branch mirroring.  We are currently waiting for a new version which will do these things.

But the new release *will* rewrite the hashes of all the exported commits, because it will incorporate the branching structure from the Perforce history.

If you fork this repo, be prepared to trash it and fork again in future, and to rebase your changes on the new repo.