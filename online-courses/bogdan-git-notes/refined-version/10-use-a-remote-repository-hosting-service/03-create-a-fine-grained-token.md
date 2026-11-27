# Create A Fine-grained Token

We will not use fine-grained tokens.

In your GitHub account, go to Settings -> Developer settings -> Personal access tokens -> Tokens (classic) -> Generate new token -> Generate new token.

Add token name and set expiration.

You can specify repository access to `Public Repositories (read-only), `All repositories` (token will become classic) or `Only select repositories` (specific or up to 50 repositories).

You can also set `Repository permissions`.

Then click `Generate token` button.

## More On Tokens

Instead of password, token will be used for communication between local repositories, local programs and remote repositories.

We can use the token to write to all repositories and read from all your repositories if they are private.

You can read public repositories without any token.

GitHub API can be used to generate new token.

We can create classic tokens or fine-grained tokens.

Classic tokens will let you access all of your repositories and let you perform different actions in your repositories.

Fine-grade tokens can be used to create more restrictive tokens (restrict to specific repositories).
