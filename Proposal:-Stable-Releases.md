In [#27](https://github.com/sudomesh/makenode/pull/27#issuecomment-375674181) (thanks to @bennlich), we started to discuss how to prevent node operators from using too-unstable versions of this repository that cause trouble in production.

@gobengo proposed a general framework for helping with this, which would move this project toward what some call [Continuous Integration](https://tools.ietf.org/html/draft-unify-nfvrg-devops-06#section-3)

> One prerequisite that helps with that is to define 'unstable code', and
write a program that returns true or false if a given state of the code is
'unstable', ie write a test. Don't accept changes into master that don't
pass the test. If code passes the test and gets into master but then is
deemed 'unstable', revert the merge, update the test so that it wouldn't
have allowed the old bad code, fix the code, and then try again to get it
into master.

@jhpoelen described common past stability issues, as well as some relevant questions that could lead to a better release process.

> The issues with makenode that I have observed over the last year or so, are out-dated dependencies, and issues reaching secrets.sudomesh.org to obtain mesh ip. Neither of these issues would have been prevented with your solution because both issues are caused by things outside the program.
>
> However, if we do encounter stability issues, I'd suggest to use a regular release mechanism: tag a release, describe what changed, and describe how folks get used the stable version instead of the latest. This also implies that we have to figure out what stable means, along the lines of @gobengo . Do we test on all platforms? What kind of tests do we run? Which routers do we include in integration testing?

## Proposal: Separate 'master' branch from 'releases'

Author: @gobengo

While we want master to be as stable as possible, it's inevitable that occasionally imperfect code will get into 'master'. But we also want new features to be re-integrated into master (with other features) as fast as possible so that we have tight feedback loops, and are integrating as small of changes as possible. It's easier that way.

In addition, we probably want more step of governance and verification before we tell anyone "hey, go use what's in master. it's a good idea". i.e. we want to *explicitly* release code from master into production.

What is a release?:
* A git tag like releases/1.0.0 - the version number should follow semantics of [semver](https://semver.org)

Release process (open to feedback):

1. Determine new version number according to semver rules, e.g. by asking yourself "is this backward compatible?" (if no, increase major version). else "is this adding new functionality?" (if yes, increase minor version). Else patch version.
1. Branch off of master (usually, may branch off of a previous release for an unexpected bugfix), name the new release "releases/x.x.x", where "x.x.x" is the semver version number you determined a minute ago.
1. Start a discussion with others to seek consensus on making the release.
  * A straw man way of doing this on GitHub would be to make a pull request form "releases/x.x.x" to "released". The "released" branch would not be intended for use by anyone, only to serve as a PR target for social discussion.
1. Release checklist - Include this checklist in your release pull request
* [] - CHANGELOG file describes new release in human-readable format
* [] - Manual Tests pass - If there are not automated tests, at least 2 people other than the release initiator should verify that the new release branch works for them. When these testers report success/failure, they should report the specific commit hash that they tested.
* [] - Automated tests pass - An automated test runner like [travis-ci](https://travis-ci.org/gobengo/exitnode/branches) should run at least some trivial test on the PR and mark the build as green. The automated tests should get more advanced over time.
* Add your thoughts here
