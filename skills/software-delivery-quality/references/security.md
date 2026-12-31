# Security of the code

Start from three questions: who can reach this part, which data it touches, what someone who misuses it can do. Apply only the relevant checks: a program without a network and without confidential data needs few, one that receives commands from other devices needs many.

## During development
- **Incoming data:** treat as untrusted everything that arrives from users, files, the network, other devices and sites. Check type, length and allowed values where the data are received, not only on the screen.
- **Commands and queries:** use parameters for the database and argument lists for external programs, never text joined by hand. In web pages escape the text that is shown. In file paths prevent leaving the intended folder, also with compressed archives.
- **Access:** check the authorisation where the action is carried out, at every request. Hiding a button is not a protection. Provide for revocation.
- **Passwords and access keys:** never in the code, in the history of changes, in addresses or in error messages. Passwords are stored only with a dedicated function (for example Argon2 or bcrypt), secrets in the protected store of the system.
- **Sessions and cookies:** a random identifier, renewed after login, with an expiry and invalidated at logout on the server too. Cookies `HttpOnly`, `Secure` (with HTTPS) and `SameSite`.
- **Requests from other sites (CSRF):** if access relies on cookies, every action that changes something requires a one-time code of the page or a check of the origin. Read-only requests change nothing.
- **Rate limits:** on login, codes, submissions and heavy operations. Answer with a clear error and a waiting time, without blocking the other users.
- **APIs and automatic notices from other servers:** verify the signature on the original content with a constant-time comparison. Against replays, refuse messages that are too old and identifiers already received.
- **Logs:** no secrets and no unnecessary personal data, not even in full errors.
- **Connections to others:** always check the identity of the server before sending keys or data. Do not disable the check of certificates to get around an error.
- **Network:** open only what is needed and only to those who need it. Use encrypted connections outside the computer; if that is not possible on a local network, say so.
- **Initial values:** the default choice is the most cautious one.

## Severity
- **P0:** anyone who reaches the program can read, change or block something in normal use, or a secret is already exposed.
- **P1:** the damage is serious, but it takes a particular condition: a feature normally switched off, a position in the network, a step by the user.
- **P2 or P3:** the damage is small or temporary and touches neither data nor access.

A defect inherited from other code has the same severity as a new one: whoever uses the program does not see the difference.

## Before delivery
1. Read the changes again looking for ways to abuse them.
2. Test the refusals: without access, with insufficient permissions, with expired access, with malformed or huge data, with too many requests, with a signed message sent twice.
3. Run the project's security scanner, if there is one, and consider every report.
4. Look for secrets and personal data in what will be published, history included.

A secret that has already been published must be revoked and replaced: deleting it from the file is not enough.
