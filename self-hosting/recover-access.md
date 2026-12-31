---
title: Recover access
description: Reset a password or turn off two-factor authentication from the command line, without email.
order: 9
---

# Recover access

The "forgot password" form sends an email. If your instance has no working mailer, or the owner cannot sign in, use the commands on this page.

With the one-container install, add `docker exec snapsbrew` before each command. For example:

```bash
docker exec snapsbrew php artisan snapsbrew:user:list
```

With Docker Compose, add `docker compose exec web` before each command.

## Find the user

List the users of the instance:

```bash
php artisan snapsbrew:user:list
```

To show only the users whose name or email contains a text, add `--search`:

```bash
php artisan snapsbrew:user:list --search=person
```

The table shows the ID, the name, the email, the company, the owner flag and the creation date of each user.

## Set a new password

1. Run the command with the email of the user:

   ```bash
   php artisan snapsbrew:user:password person@example.com
   ```

2. Type the new password.
3. Type the new password again.

The command has these options:

| Option | What it does |
|---|---|
| `--password=<new password>` | Sets the password without a prompt. Use it in a script. |
| `--generate` | Makes a random password of 32 characters with no symbols. The command shows it one time. |
| `--reset-two-factor` | Turns off two-factor authentication for a user who lost the device. |

You cannot use `--password` and `--generate` together. If the command cannot prompt, for example in a script, give `--password` or `--generate`.

The new password must obey the same rules as the web form.

CAUTION: A password in `--password` goes into the shell history. Use the prompt or `--generate` when you can.

## What the command also does

- It ends the "Remember me" logins of the user.
- With the `database` session driver, it removes the web sessions of the user.
- With other session drivers, each web session of the user ends at its next request, because the password changed.
- With `--reset-two-factor`, it removes the two-factor secret and the recovery codes. The user can turn on two-factor authentication again in **Account > Security**.

The command revokes all the API tokens and the OAuth connections of the user. Create a new token for each integration in **Account > Developers**, and connect the MCP clients again.

The "forgot password" form revokes them too. A password change in the account settings keeps them.

The signed URL keys continue to work, because published images use them. To stop a key, revoke it in **Account > Developers**.

## Lost the owner account

If nobody can sign in as the owner:

1. Find the owner with `php artisan snapsbrew:user:list`. The **Owner** column shows `yes`.
2. Set a new password with `php artisan snapsbrew:user:password <email>`.

If the owner account is gone, make another user the owner:

```bash
php artisan snapsbrew:install --promote=person@example.com
```

## Lost the setup URL

While the instance has no account, show the setup URL again:

```bash
php artisan snapsbrew:setup-url
```

If an account exists, the command says that the setup page is closed.
