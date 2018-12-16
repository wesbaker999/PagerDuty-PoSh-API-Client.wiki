# Raising an incident

Haha, now I see why I'm confused.  I started investigating this thinking it was the v2 EVENTS API, but this the V2 REST API.

This API does support raising an incident (https://v2.developer.pagerduty.com/docs/send-an-event-events-api-v2), but really, this PowerShell module is overkill for raising events, and that is my current need.  There is security risk as well because the API Key (which allows full access to your account!) is stored in plain text when you install this module, so it is not suitable to install on shared systems where others might be able to obtain access to the file system.

FOr now, I'm abandoning this project....shortlived effort but it's great code~