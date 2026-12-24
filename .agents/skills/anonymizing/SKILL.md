---
name: anonymizing
description: "Anonymizes details of outside projects in text this repo publishes. Use whenever drafting a PR, commit message, issue, comment or any file in this repo, including a sample inside a skill."
metadata:
  internal: true
---

This repo is public. Its skills are refined on, and tested against, projects that are often private. Anonymize every detail that comes from such a project, so that a reader learns what the change does and nothing about the project.

## What is private

A project outside this repo is private until you confirm that it is public. Every detail that comes from a private project is private:

- names of companies, products, repos and people
- links, and PR and issue numbers
- file paths, code identifiers, and test and field names
- what the product does
- screenshots and recordings

## How to anonymize

- **Keep the information.** Show the same change, result or failure, with the same structure.
- **Make up every identifier.** Take the new names from an unrelated kind of product, so that they also hide what the real one does. Use the same made-up name each time the real one appears.
- **Say so once.** State one time in the whole text that details are anonymized for privacy reasons, however many samples it holds.
- **Describe the project by type**, such as "a private iOS app", when the reader needs to know what the skill ran on.

For example, a skill ran on a private project and produced this test name:

> `VoucherTests.swift`: `refundsExpiredVoucher`

Publish it as:

> `TicketTests.swift`: `closesOverdueTicket`

## Check

Check the draft before you post or commit it, because GitHub keeps earlier versions of an edited description. Trace each name, link, number, path, identifier, sample and image to its source. Pasted output needs the closest look, since it can hold private names that no sentence mentions.

The draft is done when every one of them comes from this repo, from a project you confirmed is public, or from your own invention.
