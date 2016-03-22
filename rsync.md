Rsync
=====
```
rsync -avzn user@server:remoteDirectory localDirectory
```

example: `rsync -avzn foo@bar:~/directory .`

- `a`: archive
- `v`: verbose
- `z`: compress
- `--exclude .git`: exclude directory
- `n`: dry run
