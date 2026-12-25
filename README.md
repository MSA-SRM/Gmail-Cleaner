# Gmail Cleaner

A Chrome extension to help you free up Gmail storage without losing mail you need.

> **Status: early stage.** There is nothing to install yet. Everything below is a plan, not a list of working features.

This is an independent, third-party project. It is not affiliated with or endorsed by Google.

## The problem

Some student Google accounts have a small storage limit that can't be upgraded, and Gmail can take up most of it. When the space runs out, people delete mail in a hurry and can lose something important. We are starting with SRM students' Gmail inboxes and plan to support any Gmail account later.

## Planned approach

The first version will work on the Gmail page itself. It will use Gmail's own search operators to find mail that takes up space, then guide you through selecting and deleting it. For example:

- `larger:10M` finds large messages
- `has:attachment older_than:1y` finds old mail with attachments
- `category:promotions` finds promotional mail

This version won't need you to grant access to your account through a Google sign-in. A later version may use the Gmail API.

## Safety principles

- **Preview first.** You see what will be affected before anything happens.
- **Protect important mail.** Starred messages, official mail, submissions and anything you mark "keep" are protected.
- **Trash first, with undo.** Emptying Trash is always a separate, explicit step. Mail in Trash still counts towards your storage until then.
- **Stay in the browser.** No server, and no email content leaves your browser.

## Contributing

- Pick an open issue, or open one to discuss an idea before you build it.
- Work on a branch and open a pull request that links the issue. Changes reach `main` only through reviewed pull requests.
- Include tests with code changes.
- Record significant choices in [docs/decisions](docs/decisions/README.md).
- Never commit secrets or personal data. Keep local settings in a `.env` file, which git ignores.
- Never use real emails in issues, screenshots or test data.

## License

MIT. See [LICENSE](LICENSE).
