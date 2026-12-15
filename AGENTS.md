## Token-Saver output compression

Token-Saver is checked out at `%USERPROFILE%\tools\token-saver` on this Windows machine. For verbose, noninteractive test, lint, build, and git inspection commands, invoke its wrapper from the project directory:

```powershell
py "$env:USERPROFILE\tools\token-saver\scripts\wrap.py" '<original command>'
```

Keep the original command as one shell-quoted argument. Preserve its exit status and do not rerun a failing command just to obtain uncompressed output. Use ordinary tools for exact source reads and edits, interactive commands, redirections, and complex shell pipelines. Do not wrap Token-Saver itself or a command already using `wrap.py`. Normal sandbox and approval rules still apply to the original command.

On other machines, provision Token-Saver and Python there and use paths appropriate to that environment.
