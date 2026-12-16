# Subscription Leak Finder

Drop in a bank or credit card CSV export and find the recurring
charges quietly draining your account. Everything is computed
locally in your browser. Your financial data never leaves your
computer. A Content Security Policy in the page blocks all network
requests, so that is enforceable, not a promise.

Live demo: https://dylanquick.github.io/subscription-leak-finder/

## What it does

- Detects recurring charges from charge intervals: weekly, every
  two weeks, monthly, quarterly, and annual.
- Normalizes merchant names so billing variants of the same
  service group together.
- Flags price increases, overlapping services, converted free
  trials, double billing, and recently started charges, ranked
  by yearly dollar impact.
- Shows total recurring cost per month and per year, a monthly
  spend chart, and each merchant's charge history with the next
  expected charge date.
- Keep or cancel checklist with a running savings total and a
  copyable summary.
- Sample data button loads a fake 12 month statement with planted
  leaks, so you can see it work without uploading anything.

## Getting your CSV

Log into your bank or card website, find Download or Export under
account activity or statements, choose CSV, and pick the longest
date range offered, ideally 12 months. Annual subscriptions only
appear if the file covers them. If your export includes an account
number column, delete it first. The tool does not need it.

## How it works

Plain HTML, CSS, and vanilla JavaScript in one file. No build
step, no dependencies, no tracking. Delimiter sniffing and header
detection handle common bank formats, split debit and credit
columns, and accounting-style amounts.

## Limitations

Detection is heuristic. Short files miss annual charges. The tool
cannot know whether you use a subscription, so flags are review
prompts, not verdicts. Amounts are as exported by your bank.
Illustrative only, not financial advice.
