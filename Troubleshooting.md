Subtle issues with CMS can arise from old versions of libraries or supporting software. Please ensure you are running the minimum versions of each dependency (described in README.md).

Here are some known symptoms and their causes.

**Symptom:** Error message "Cannot determine OID of function lo_create"  
**Possible cause:** Your database must be at least PostgreSQL 8.x to support large objects used by CMS.

**Symptom:** Exception containing "ranking_view is None"  
**Possible cause:** You need to start ScoringService

**Symptom:** ERROR [EvaluationService,0] Error in a call without callback: (u'someuser', 1)  
**Possible cause:** A user was added. You need to restart ScoringService. (see issue #4)

**Symptom:** Ranking Web Server misbehaving  
**Possible cause:** Ensure you are running Tornado 2.0 or higher. (see issue #2)

**Symptom:** Message from ContestWebServer such as:
```
WARNING:root:Invalid cookie signature KFZzdW5kdWRlCnAwCkkxMzI5MzQzNzIwCnRw...
```
**Possible cause:** The contest secret key (defined in cms.conf) may have been changed and users' browsers are still attempting to use cookies signed with the old key. If this is the case, the problem should correct itself and won't be seen by users.