This page is about Prototyping linkable static pages and the workflow to follow.

## Known Issues

We have found, and developers of Whitehall Publisher are also aware, that there isn't a "good" way to build Whitehall style multiple page content that is accessible in way for groups of people to review and feedback, i.e. present it in a prototype.

The GDS Prototype Kit is built with services in mind and is not directly linked to Whitehall page compliancy in an out of the box way.

It is not possible to use the Whitehall Publisher suite. You cannot use the live environment as it would clog it up with too many drafts, which aren't coherently linkable and are only shareable as single pages with an expiry of 14 days. You cannot use the integration environment on it's own as it is redeployed nightly and loses anything drafted just on that environment. And finally, it is not possible to create a local sandbox environment because it requires to complex a set up involving back ups of existing databases and such. Note that we tried the later and documented it on [https://github.com/digital-land/local-plans-home/wiki/Running-Whitehall-locally-on-Windows](Running Whitehall locally on Windows)

## Possibility identified

We have identified, and received confirmation, that the best current way to create a prototype is to make static copies of pages, either via the integration environment (recommended) or by taking copies of live pages on GOV.UK and making static pages from those. Logins can be granted much more easily for the integration environment as it is separate from the live environment user management and the GDS Prototype can handle static pages.

## Workflow

Therefore we have set up the following workflow: 
![image](https://github.com/digital-land/local-plans-home/assets/114409037/c05848d1-13c5-47a7-a73e-86ede51a4ec9)



