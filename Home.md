#### Welcome to the Email Poller wiki!

Email Poller is the process of automatically reading the unread emails from specified email account in certain period of interval to perform some operation dynamically.

![Email Poller System](https://github.com/ran-jit/EmailPoller/blob/master/resources/email-poller-internal.jpg)

The following inputs are required for email polling actions,
  1. Protocol - Email server protocol - ex: "imaps"
  2. Hostname - Email server host name - ex: "imap.gmail.com"
  3. Username - Email account username
  4. Password - Email account password
  5. Look-up Folder - The folder to reading the emails - ex: "INBOX"
  6. TLS Enabled - Email TLS configuration (default: false)
  7. Email Message Action Factory – Factory to process the email message actions

#### Example
  * Examples are committed in test package.

#### Note
  * The POP3 server does not keep the email flag (read/unread) information. Whenever we are initiating the search request in email server, returns all the email messages. Due to this reason, the email poller system supports only IMAP server accounts.

## Downloads
  * [https://github.com/ran-jit/EmailPoller/releases/tag/1.0](Email Poller - 1.0)