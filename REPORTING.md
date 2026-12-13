# Reporting guide

A good report tells us what you saw, where you saw it, and what you expected instead.

## Every report

- **One problem per issue.** If you found three things, open three issues.
- **Say where it happened.** The screen (for example Feed, Brand Kit, Finance → Reports), your
  browser, and your device.
- **Steps we can follow.** Number them. Start from a screen anyone can reach.
- **What happened, and what you expected.** Two short lines are enough.
- **A screenshot or short recording** when the problem is visual. Crop out private data.
- **Plain words.** Write it the way you'd tell a teammate.

## If you use AI

You can use AI to help you write a report. You still own every line in it.

1. **Say so.** Every form asks how you used AI. Answer it honestly. Saying you used AI doesn't
   lower an issue's priority. Hiding it does, once we notice.
2. **Reproduce it yourself.** Only report what you saw happen in Crelius with your own eyes. Don't
   report a bug an AI predicted, guessed, or "found" by reading the page.
3. **Check every fact.** Steps, screen names, button labels and error messages must match what's
   on the screen. AI often invents them.
4. **Don't guess about the code.** The code is private, so neither you nor an AI can see it. Leave
   out file names, function names, stack traces you didn't see, and "the fix is probably…".
   Describe the behaviour, and we'll find the cause.
5. **Cut it down.** Remove the summary, the headings nobody asked for, the list of possible causes
   and the closing paragraph. If a sentence doesn't help us reproduce or understand the problem,
   delete it.
6. **Don't paste whole AI output.** Put the main point in your own words. If you need to quote a
   piece of AI output, put it in a quote block and say where it came from.
7. **Keep it human.** Don't use AI to open issues in bulk, to reply in comment threads, or to argue
   for an issue. We read every issue ourselves and expect a person to answer our questions.

We close reports that describe things that don't exist in Crelius, that we can't reproduce
after asking once, or that look bulk-generated.

## Ideas and improvements

- Start with the problem, not the feature: "I can't tell who approved an expense" beats "add an
  approval history panel".
- Say who it's for (a member, a lead, an admin, a finance head) and how often it comes up.
- One idea per issue.

## Security

Don't open a public issue for a security problem. Use
[private reporting](../../security/advisories/new).
