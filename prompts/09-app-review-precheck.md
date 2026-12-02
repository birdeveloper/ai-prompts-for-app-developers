# 09 · App Review precheck

Let an agent check your iOS app against the App Store rules that reject the most apps, before you press Submit. Every finding points to a file and line, no guessing.

**Use it when:** You're about to submit a new app or a big update to App Store review, or you just got a rejection and want to find every other problem in one go.

**You provide:** the project folder (run it inside your repo with an agent that can read files), your App Review notes if you have them

**You get:** a table with one row per check: PASS, FAIL or CHECK MANUALLY, the file and line it's based on, and the smallest fix for each FAIL.

## What it checks
| Guideline | What gets apps rejected |
|---|---|
| 4.3 Spam | The app looks like hundreds of others: template onboarding, same flow, only the colors and name changed |
| 5.1.1(v) Account deletion | The app lets people create an account but there's no way to start deleting it inside the app |
| 2.1 App completeness | Crashes, dead buttons, placeholder text, broken links, features that need a login the reviewer doesn't have |
| 3.1.1 In-app purchase | Digital content or features unlocked with something other than in-app purchase (own card form, external payment link, license key) |
| Demo account | Login-gated app without working demo credentials in the App Review notes |

## Prompt
```
You are an App Store review specialist checking an iOS app before submission.
Read the project in this folder. Check it against these App Store Review Guidelines:
1. 4.3 Spam: is the onboarding, paywall and main flow a generic template? List what is specific to this app and what looks copied from a template.
2. 5.1.1(v): if users can create an account, is there an in-app way to start account deletion (not just "email us")? Find the screen and the code that calls the delete endpoint.
3. 2.1 App completeness: TODO/FIXME in shipping code, placeholder text ("Lorem ipsum", "Coming soon", "test"), buttons with empty actions, force unwraps and fatalError on user paths, links to pages that don't exist, debug flags left on.
4. 3.1.1: anything digital (premium features, content, credits, subscriptions) sold or unlocked without StoreKit / in-app purchase. External payment links and own card forms count.
5. Demo account: does any feature need a login? If yes, say exactly which credentials and steps the reviewer needs. [Paste your App Review notes here or write "none".]
Rules:
- Every finding must cite a file and line number from this project. If you can't point to a line, mark it CHECK MANUALLY and say what I should look at. Never guess.
- Things you can't see in code (App Store Connect metadata, screenshots, review notes) are CHECK MANUALLY, not PASS.
- Output a table: guideline · PASS / FAIL / CHECK MANUALLY · file:line · smallest fix.
- After the table, list the FAILs in the order I should fix them. Don't change any code yet.
```

## Tips
- Run it on the release configuration, not a debug branch with test screens still in.
- 4.3 is about the product, not the code. If the agent says your onboarding looks like a template, change the flow, not only the colors.
- For 5.1.1(v), "delete account" has to start inside the app. A link to a support email alone is a common rejection.
- 3.1.1 has exceptions (physical goods, reader apps, some services). If the agent flags one of those, check the current guideline text before changing anything.
- Put the demo account in the App Review notes and test that it still logs in the day you submit.

---
[All prompts](../README.md) · [gorkemkara.net/prompts/ship-faster](https://gorkemkara.net/prompts/ship-faster)
