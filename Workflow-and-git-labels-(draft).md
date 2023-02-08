1. Developer opens PR with labels `area/<what part of application changes were made>`, `On Review`
1.1. When PR can be built and deployed, `Ready for Testing` label should be added as well. It would be a signal for tester to start working on PR verification.
2. After tester verified current state of code in PR (it's not necessary PR to have approves at that moment), tester replaces `Ready for Testing` label to `tested`.
2.1. If tester needs finds the code is incomplete (contains bugs, or not covers all requirements to close the task), he unassign the `Ready for Testing` label and return it to the development with comment.
3. If developer needs to change something in `tested` PR, he pushes changes, removes `tested` label and returns `Ready for Testing` label. This signals to tester that PR was changed and new testing (as well as possible test code changes) are needed.
4. Steps 2-3 can be repeated several times.
5. When PR is approved, label `tested` was put last time AFTER the pushing of last commit to PR, developer replaces `On Review` label with `Ready to Merge` one.
6...
7. PROFIT!


Note: ideally, all above can be automated with instruments provided by github: https://github.com/telstra/open-kilda/issues/5077