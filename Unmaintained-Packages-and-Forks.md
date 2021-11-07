# Background

MELPA is trying to make the Emacs community better by providing code reviews and maintaining some semblance of organization within the package community. The fact that someone created a package and posted it online means they, and whoever submitted the package, cared about that package at some point and may still feel ownership of that work. Thus MELPA does not just allow others to take ownership of a package without due diligence. Anything else would be disrespectful to the original author and ultimately bad for the community.

With that said, it does happen that a package becomes "unmaintained". This means that the package has significant outstanding maintenance issues. A rock solid package with an inactive maintainer is a non-issue. Checkdoc warnings and deprecation warnings during a byte-compile are not a big deal.  Medium deals are things like namespace violations.  Big deals are things like incompatibility with current versions of package dependencies or modern Emacs version, or other compile-time/runtime _errors_

# How to Handle Packages that Need Attention

Presuming a package is *unmaintained*, based on the guidelines above, and you believe a fork is necessary and you want MELPA to point to your fork, the following **must** be done:

## Reach out to the author through their public email address.

Contact through GitHub is not reliable. An email address can sometimes be found in the header of their packages or their GitHub profile. In your correspondence, determine what the state of the package is from the author's point of view and how you can help keep the package active. Some options to discuss,

- The author wants to maintain ownership of the package but is willing be more active in reviewing your changes.
- The author doesn't want to maintain the package anymore but doesn't want to hand the package over to just anyone.
- The author is happy to let you take it over.
- The author is unresponsive.

Each option is outlined below.

### The author wants to maintain ownership of the package but is willing be more active in reviewing your changes.

Problem solved.

### The author doesn't want to maintain the package anymore but doesn't want to hand the package to just anyone and doesn't know you.

Please don't take offense. Typically if an author writes a package they may have attachment to the package and not want to just throw it aside to just anyone. In this case there is some responsibility on the author to help facilitate additions of new contributes and potentially a new maintainer while still maintaining ownership.

In this case we recommend the original author start accepting and reviewing pull requests for a short time until they can make a call on whether the contributor can become a maintainer with commit access.

We might suggest an *organization* is created if the original author wants more flexibility in adding contributors.

### The author is happy to let you take it over.

In this case we suggest the original author transfer the repository to an organization and then add *you* as a maintainer of the package. It is fine for the original author to maintain ownership over the package, in our mind they are the most trusted source for that package since they are the original author, but let you have full commit access.

### The author is unresponsive.

"Unresponsive" is a bit subjective, but from our perspective an adequate attempt to contact the author is a couple emails, one to two weeks apart, and no reply for a month. Yes it's a long time, but again we want to respect the original author's time and their original contribution to the package.

## Other Things to Note

* The new maintainer must have experience. E.g. maintains/contributes to an existing elisp package, has other visible community contributions, or can be vouched for by such a person.

* Decisions will lean in favor of the original maintainer.  "I'll be a better maintainer" might well be true but being the original maintainer carries more weight and, as noted above, is respectful to the author's original contributions.

* The best way to earn creditability towards being able to maintain a package is to simply *open a series of PRs on the original repository that fix major issues one by one*. This has many benefits,

    * It shows the severity of the current issues; maybe these issues aren't severe and a a new maintainer isn't warranted (yet)
    * It demonstrates an actual plan for fixing the existing issues instead of just just putting a new maintainers name on it and doing some refactoring like splitting the package into 5 different files.
    * It potentially addresses the issues outright.  I.e. it gives the original maintainer a chance to hit merge and say thanks, which is perhaps much less confrontational than messages that say "you're not doing anything, mind if I take over your project?"
    * It's a public demonstration of one's ability to write and improve code, rather than introducing bugs and unnecessary code diffs.

# Forking a Package

Forking a package that replicates the same functionality is reasonable in some cases but it is *always better to improve the existing package*. Having multiple packages with the same functionality means more confusion for users (e.g., which package do I pick?) and fractured functionality (e.g., package A does X, package B does Y, and I can't run both A and B).

Using a fork (duplicating the code but changing the name) is the worst of forking because it means that little to no functionality is being added but now there are two packages. In the case of an unmaintained package it is always better to find a way to preserve the package name and revive the project.