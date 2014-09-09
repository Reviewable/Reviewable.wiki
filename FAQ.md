#### Why do you ask for write access to my repos!?

Sorry about that -- we swear we'll never muck around with your code.  We do need read access to your repo to compute all those lovely diffs, though, and unfortunately GitHub's [permission scopes](https://developer.github.com/v3/oauth/#scopes) don't distinguish between read and read/write access.  Also, we post pull request comments on your behalf, which GitHub considers as "writing to the repo".

#### How do I get to my reviews?

There's no review dashboard yet, but every pull request in a connected repo will have a link to the corresponding review that looks like this: <img src="https://reviewable.io/review_button.png" height="40" alt="Review on Reviewable"/>
