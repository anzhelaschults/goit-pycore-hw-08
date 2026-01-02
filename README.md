# Assistant Bot with Data Persistence
Command-line address book with automatic save/load using pickle. 

## Features
- Contact management (add, change, view)
- Birthday tracking
- **Data persistence** - saves to `addressbook.pkl` on exit, loads on startup

## Usage

```bash
python3 assistant_bot.py
```

## Commands
`add [name] [phone]` | `change [name] [old] [new]` | `phone [name]` | `all` | `add-birthday [name] [DD.MM.YYYY]` | `show-birthday [name]` | `birthdays` | `exit`

