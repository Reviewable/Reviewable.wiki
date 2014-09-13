#### Why do you ask for write access to my repos!?

Sorry about that -- we swear we'll never muck around with your code.  We do need read access to your repo to compute all those lovely diffs, though, and unfortunately GitHub's [permission scopes](https://developer.github.com/v3/oauth/#scopes) don't distinguish between read and read/write access.  Also, we post pull request comments on your behalf, which GitHub considers as "writing to the repo".

#### How do I get to my reviews?

There's no review dashboard yet, but every pull request in a connected repo will have a link to the corresponding review that looks like this: <img src="https://reviewable.io/review_button.png" height="40" alt="Review on Reviewable"/>

#### If I connect a repo, do I have to use Reviewable for all the PRs?

No, not at all.  While every pull request will automatically get a button linking it to a Reviewable review, you can just ignore it and conduct the review in GitHub (e.g., if the change is very small).  Reviewable will close the review when you close the PR.

#### Can I mix using GitHub and Reviewable on a PR?

Yes, but the experience won't be optimal.  While comments posted in one will also appear in the other, line comments will turn into top-level comments due to the systems' irreconcilable approaches to line numbering.  Also, Reviewable expects that all participants are using its system for tracking unreviewed files and unresolved comments, so if some people are using GitHub those counters probably won't be right.

#### I have a question you didn't answer.

Please drop by the [chatroom](https://gitter.im/Reviewable/Reviewable) or [email us](mailto:support@reviewable.io) and we'll get it answered right away!
