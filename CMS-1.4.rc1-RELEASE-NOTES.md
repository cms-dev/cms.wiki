Release date: November 1, 2018

Link to package: https://github.com/cms-dev/cms/releases/download/v1.4.rc1/v1.4.rc1.tar.gz

This is the second release candidate for version 1.4 of CMS, which improves on the previous one by fixing some minor bugs and updating some translations. It is considered stable and is recommended over the old 1.3 for anybody new to CMS. If you are currently using CMS 1.3, we will continue backporting security fixes until the 1.4.0 release, but you should start thinking now about migrating.

With this second RC we are further approaching the release of version 1.4.0. This will happen when, after greater adoption, we will become confident that the release will work smoothly for everyone. In the meantime we will continue to iron out any bug that gets reported and we encourage the community to submit updated translations of the contest interface; see https://cms.readthedocs.io/en/v1.4/Localization.html#for-translators for instructions.


What's new (with respect to v1.4.rc0)
-------------------------------------

- Updated Spanish, Latvian, Vietnamese and Lithuanian translations.
- Fixed the AWS web client being unable to issue RPCs (this affected the overview and resources pages).
- Fixed the output of testcases not being included in contest dumps.
- Fixed RWS miscalculating the score when using the new score mode.
- Fixed the memory measurements not being displayed when they were between 1000 and 1023 KiB, MiB, ...
- Fixed the translations not being correctly installed on the first try.
- Fixed some evaluation details remaining hidden during the analysis phase.
- Fixed a malformed query in the user details page in AWS.