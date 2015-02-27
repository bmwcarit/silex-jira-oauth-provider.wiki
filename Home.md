Silex JIRA OAuth Provider
=========================

The Silex JIRA OAuth Provider provides a simple mechanism to enable your
applicaton to use the [Atlassian JIRA REST API]
(https://developer.atlassian.com/display/JIRADEV/JIRA+REST+APIs) without the
need of password transmission. Instead of using basic authentication an access
token is created using JIRAs OAuth interface. This token can then be used with a
[Guzzle HTTP Client](http://guzzle.readthedocs.org/en/latest/) to retrieve,
modify and create issues in JIRA.
