# Security procedures
I treat security issues in the plugin very seriously. Even though I dedicate time designing the code to avoid such problems, new vulnerabilities may occasionally be discovered.

## Disclosure policy
I practice responsible disclosure, which means I have a policy of disclosing all security issues that come to my attention, but only after I have solved the issue and given subscribed Moodle sites (this offer is coming soon) time to upgrade or patch their installations.

I ask that when reporting a security issue, you observe these same guidelines, and beyond communicating with me, do not share your knowledge of security issues with the public at large.

## How can you report a security issue?
Please send me an email to jerome@mouneyrac.com.

Please do not post about security issues in this tracker, in the forums on moodle.org or elsewhere. This will cause the issue to be more widely known before a fix can be prepared.

## How I deal with a reported security issue
I reviews the issue and evaluates its potential impact on all supported versions of the plugin.
I works with the issue reporter to resolve the problem, following the Security issue development process and keeping details of the problem and its solution hidden until a release is made.
New versions are created and tested.
New packages are created and made available on the private github repository first then in the public github repository and download.moodle.org.
Advisories are mailed to administrators of subscribed Moodle sites, giving a period of time when they can upgrade before the issue becomes public.
A public announcement is made about the security issue in the tracker issue.

## Security issue development process
Issues identified as security issues are resolved in a slightly different way, in order to achieve responsible disclosure.

Security issues should not be listed in the private repository till a fix is release in the private repository.
Solutions to security issues should not made available in public repositories.
If a developer has shared a solution as Git branches via Github, they should be asked to provide the solutions as stand-alone patches attached to the issue and to remove the solution from Github.
Details of security issues will be shared with subscribed admins as soon as the fix is release in the private repository.
Details of security issues will not be publicly announced until a week after a public release to allow admins to update.
