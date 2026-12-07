# Co-authored commits

Git records extra authors with a trailer at the end of the commit message:

```
Co-authored-by: Name <email@example.com>
```

Rules that matter:

- The trailer goes in the last paragraph of the message, after a blank line.
- One trailer per line, one line per co-author.
- GitHub shows each co-author on the commit and links them to their profile when the email matches an account.
- Squash merges keep the trailers of the squashed commits only if they are copied into the final message.
