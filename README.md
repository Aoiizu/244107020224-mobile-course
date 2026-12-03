# Reflection - Week 14: Deployment and Monitoring

## 1. What evidence is needed before expanding a beta release?
Before I invite more people, I want to know exactly what the testers have: the version, the commit, and that the checks passed. Then I want real people to have installed it and gone through login, search and the announcements on their own phones. I would also check the dashboards, but only after proving that the monitoring works. If no report ever arrives, an empty dashboard just looks like good news. And every problem someone reports needs steps to reproduce it and a decision. If it only worked on my phone, I would not expand yet.

## 2. How would you decide to hold or continue a release?
I would hold if something people need every day breaks, like login or the announcements, if several testers see crashes, or if someone's data could be exposed. I would continue if the problems are small, have a fix planned, and don't stop anyone from using the app. Before deciding, I would try to reproduce the issue and find it in a stack trace. Numbers like crash-free users only tell me that something might be wrong, not why. Either way, I would write down the reason, the evidence and who fixes it.

## 3. What data does a monitoring service not need to receive?
It doesn't need anything personal or secret: passwords, tokens, emails, phone numbers, user IDs, or what people type, like search text or chat messages. To understand how the app is used, an action name and a screen name are enough. That's all my events send, and the assistant hides numbers and emails before a message leaves the phone.