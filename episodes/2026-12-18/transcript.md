# Google details development on both sides of the air gap

## Intro

Previously in Hybrid Cloud. Google has explained how teams can test software outside an air gap before deploying it inside one, and which developer tools are still to come.

## What teams can test outside the air gap

Imagine your team owns an internal application that will run in a facility with no internet connection. Instead of waiting for a physical test rack, you can use Google Distributed Cloud Sandbox to validate that the application works with the platform's storage and network isolation. Use synthetic data, and test that deployment works with only the dependencies you package. A successful sandbox test is not permission to move the bundle across a security boundary. Your own review and transfer controls still apply.

## What is available inside the air gap

Google says Gemini on Distributed Cloud is available today, and enterprise search is in preview. Google Antigravity on Distributed Cloud is described as upcoming, not generally available. The two announcements concern different environments: a cloud hosted sandbox for testing, and an isolated deployment for work that cannot leave the perimeter. Before planning around either, check the product documentation and your own approved environment. The links are in the show notes.

## Close

That's Previously in Hybrid Cloud. Thanks for listening.

## Sources

- [Google Cloud: Develop for behind the air gap with GDC Sandbox](https://cloud.google.com/blog/topics/hybrid-cloud/develop-for-behind-the-air-gap-with-gdc-sandbox)
- [Google Cloud: Antigravity on Google Distributed Cloud](https://cloud.google.com/blog/topics/hybrid-cloud/high-side-devx-with-antigravity-on-google-distributed-cloud)
- [Google Cloud: GDC Sandbox documentation](https://docs.cloud.google.com/distributed-cloud/sandbox/latest/overview)
