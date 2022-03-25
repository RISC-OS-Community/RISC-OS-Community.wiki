We encourage Software Testing Practices at the best of our abilities through:

- Test Automation
- TDD / BDD approaches

The main converging branch of all the daily changes, after such changes pass all the automated tests, is the Develop branch.

Changes should be pushed in develop only after they passed all the available automated tests (and possibly extra manual tests too).

When changes reach enough "development maturity" to represent a User-Facing features or they reach the target for which the "next-release" has been planned for, they should be merged in the main branch (this does NOT mean main is a release!).

Usually new releases are cut from the Main branch, so this gives development teams space to continue to develop new features and merge them in develop. While maintainers can run cumulative tests over Main and ensure the code base is ready for a release cut.

We should adopt good release cut practices where needed, so for instance, instead of releasing something straight away, we recommend to release first pre-releases as RC (Release candidate) and use a group for beta testing. Such process should not take more than 3 RC (if you're planning an RC per week, not more than 3 weeks) and if bugs are found they should be fixed using bug fixing branches and then merge into main.

## CI/CD Practices

We should use CI/CD practices where possible. 

To achieve that, we should use branching to develop a small amount of code, test that is not breaking things (aka until such code has reached _**feature completion**_ it should be merged as inactive and so it should NOT breach things and also not being usable).

Small changes as inactive are favorite where possible.

When new code reaches feature-completion, then it should be tested with integration tests and ensure it's not breaking things as active code.

At this point it should be merged as active code in the develop branch.

Also automated pull requests should always be merge in develop branch.

## When to merge in Main branch

When a set of features have reached feature-completion state a cumulative pull requests for them should be made to merge such changes from the develop branch to the main branch.

This will also trigger automation that will inform users of the imminent new RC release (this generally is done over email and social media resources for this community), so that, interested users, can get ready to start testing the imminent RC release.

No more than a "tweet" or such per day are allowed (they will be blocked), so mind that you'll have only one informational automatic message per day and ensure to make your cumulative merge when actually ready for it.
