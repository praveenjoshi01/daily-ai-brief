20 passing specs on day one. More than 34,000 ninety days later.

That is how Shopify measured its rewrite of the Storefront Renderer from Ruby to Rust, done by a fleet of coding agents across nearly 20,000 merged pull requests. Shopify published the details on December 8.

The part I'd study isn't the agents. It's the check. Correct meant the same bytes as Ruby for the same request, and the old way to test that took more than 40 minutes a round.

How the loop works:
• Specs are JSON files: database rows, a request, checks on the response. Half came from Ruby's tests, half from live differences between Ruby and Rust.
• A spec Rust can't pass yet carries a known-failure mark. If it starts passing, the run fails until the mark is removed. Progress only moves one way.
• Every pull request faces the full spec suite, a reviewer agent on a different model, and a classifier that asks yes-or-no questions about the diff.

Caveats: these are Shopify's own figures. The post names no models and gives no agent count or cost. And the method needs a reference implementation to compare against.

A question for builders: for your last migration, how long did it take to learn that a single change was wrong?

Full breakdown, with a redrawn diagram and three limitations: [link to Medium article]

#AIEngineering #AgenticAI #SoftwareEngineering #DeveloperExperience
