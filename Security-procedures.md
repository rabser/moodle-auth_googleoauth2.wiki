# Security procedures
I treat security issues in the plugin very seriously. Even though I dedicate time designing the code to avoid such problems, new vulnerabilities may occasionally be discovered.

## Disclosure policy
I practice responsible disclosure, which means I have a policy of disclosing all security issues that come to my attention, but only after I have solved the issue and given subscribed business ([http://jerome.mouneyrac.com/plugins](http://jerome.mouneyrac.com/plugins)) time to upgrade or patch their installations.

I ask that when reporting a security issue, you observe these same guidelines, and beyond communicating with me, do not share your knowledge of security issues with the public at large.

## How can you report a security issue?
Please send me an email to jerome@mouneyrac.com.

Please do not post about security issues in the trackers, in the forums on moodle.org or elsewhere. This will cause the issue to be more widely known before a fix can be prepared.

## How I deal with a reported security issue
1. I review the issue and evaluate its potential impact on all supported versions of the plugin.  
2. I work with the issue reporter to resolve the problem, following the Security issue development process and keeping details of the problem and its solution hidden until a release is made.  
3. New versions are created and tested.  
4. New packages are created and made available on the private business github repository.  
5. Advisories are mailed to administrators of subscribed business, giving a period of time when they can upgrade before the issue becomes public.
6. New packages are created and made available on the public github repository and on download.moodle.org.   
7. Some weeks later, public announcement is made about the security issue in the public tracker issue.

## Security issue development process
Issues identified as security issues are resolved in a slightly different way than other issues, in order to achieve responsible disclosure.

Security issues should not be listed in the business tracker till a fix is released in the private repository.  
Solutions to security issues should not made available in public repositories.  
If a developer has shared a solution as Git branches via Github, they should be asked to provide the solutions as stand-alone patches attached to the issue and to remove the solution from Github.  
Details of security issues will be shared with subscribed admins as soon as the fix is released in the private business repository.  
Details of security issues will not be publicly announced until some weeks after a public release to allow admins to update.
