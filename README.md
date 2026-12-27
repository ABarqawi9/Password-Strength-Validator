# Password Strength Checker and Generator

A Python command-line tool that checks how strong a password is and can generate a random one for you.

## Features

- **Strength checker:** rates a password by its length and its mix of uppercase letters, lowercase letters and digits, and keeps asking until you enter a strong one
- **Password generator:** creates a random password of the length you choose, with a minimum of 8 characters
- **Input validation:** handles invalid entries with clear messages

## How passwords are rated

| Rating | Requirements |
| --- | --- |
| Very strong | 10 or more characters with uppercase, lowercase and digits |
| Strong | 8 or 9 characters with uppercase, lowercase and digits |
| Not strong enough | Anything else |

## Run it locally

You only need Python 3. There is nothing else to install.

```bash
git clone https://github.com/ABarqawi9/Password-Strength-Validator.git
cd Password-Strength-Validator
python3 Password.py
```

On Windows, use `python` instead of `python3`.

Press `1` to check your own password or `2` to generate one.

```
Press 1 to enter your own password or 2 to generate a random password: 1
Enter a password: abcdefghij
Password is not strong enough. Please enter a stronger password.
Enter a password: Abcdefgh12
Password strength: Very strong
```

## Scope

This is a learning project. For real accounts, use a password manager to create and store your passwords.

## Possible improvements

- Include special characters in both the rating and the generator
- Use Python's `secrets` module for cryptographically secure passwords
- Explain which requirement a weak password is missing

## Author

**Abdelrahman Barqawi** · [GitHub](https://github.com/ABarqawi9)
