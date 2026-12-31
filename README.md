# Git read calibration

Yuuren Tech Open Source Research uses this public test repository to check how GitHub Enterprise Cloud records Git reads. It includes three synthetic HTTP cache response fixtures for offline tooling. Each case asks whether a shared cache may reuse a stored response without validation at the indicated age, given an ordinary GET and no other directives.

The study compares our own authenticated and unauthenticated requests with the organization's Git audit events. We report aggregate results, without publishing individual identities, raw IP addresses or credentials. The repository contains no executable tracking code. Opening these files makes no additional network requests.

This is a calibration repository. No special client, installation or action is required.
