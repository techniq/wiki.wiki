Rsync
=====
Upload
```
rsync -avr . user@server:remoteDirectory
```
Download
```
rsync -avr user@server:remoteDirectory .
```
example: `rsync -avzn . foo@bar:~/directory`

- `a`: archive
- `v`: verbose
- `r`: recursive
- `z`: compress
- `--exclude .git`: exclude directory
- `n`: dry run
