## SourceCred Admin Interface

TBD.

## SourceCred Explorer

These data models describe what values are available for the SC Explorer User Interface _per contributor_.

### Cred and Grain values

- Current Cred score
- Cred earned per `<variable time period>` (default: week)
- Cred earned over lifetime

- Current Grain owned
- Grain earned since last Harvest
- Grain earned over lifetime

Additional values are broken down by plugin:

### Discord Plugin

- Messages by time (most recent) or interval (default: last week)
- Messages' Emojis (**Note:** the SourceCred emoji counts for 16 regular emojis)
- Highest Cred-earning messages
- Highest Cred-earning messages in lifetime

### Discourse Plugin

- Posts or replies made
- Posts or replies that earned Cred (received a Like)
- Posts or replies that earned the most Cred in the last interval (default: week)

### GitHub Plugin

- Issues worked on (?)
- (Merged) Pull Requests submitted
- (Merged) Pull Requests contributed to

Detailed overviews of Plugin APIs and their data models are TBD.