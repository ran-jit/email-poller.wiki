#### Welcome to the Email Poller wiki!

Email Poller is the process of automatically reading the unread emails from specified email account in certain period of interval to perform defined actions.

![Email Poller System](https://github.com/ran-jit/email-poller/blob/master/src/main/resources/email-poller-internal.jpg)

The following inputs are required for email polling actions,
     
     * Protocol             - Email server protocol                                - ex: imaps
     * Host name            - Email server host name                               - ex: imap.gmail.com
     * Port number          - Email server port number                             - ex: 143
     * TLS Enabled          - Email TLS configuration (default: false)             - ex: true
     * User name            - Email account username                               - ex: <USERNAME>
     * Password             - Email account password                               - ex: <PASSWORD>
     * Polling delay        - Email message polling delay in milliseconds          - ex: 120000
     * Look-up Folder       - The folder to reading the emails                     - ex: "INBOX"
     * Polling thread size  - Email message polling thread size (default: 1)       - ex: 2
     * Handler factory      - Email message action handler factory

#### Example
  * Examples are committed in test package.

#### Note
  * The POP3 server does not keep the email flag (read/unread) information. Whenever we are initiating the search request in email server, returns all the email messages. Due to this reason, the email poller system supports only IMAP server accounts.

## Downloads
  * [1.1](https://github.com/ran-jit/email-poller/releases/tag/1.1)
  * [1.0](https://github.com/ran-jit/email-poller/releases/tag/1.0)