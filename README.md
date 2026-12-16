# TryHackMe Labs

My writeups for TryHackMe rooms, one folder per room.

Each folder holds the writeup for that room: what the room covers, the steps I took in order, the commands I actually ran, and what I learned. I write them up after finishing the room, so a folder with only the template in it is a room I have not written up yet.

## Labs

| Room | Difficulty | Date | Status | Writeup |
| --- | --- | --- | --- | --- |
| [Pickle Rick](https://tryhackme.com/room/picklerick) | Easy | not yet | Template only | [labs/pickle-rick](labs/pickle-rick/) |

`Status` is `Complete` only when the writeup is finished. `Template only` means the folder exists as a placeholder and has no walkthrough in it yet. `not yet` in `Date` means I have not finished the room, so there is no date to put there.

## Structure

```
labs/
  <room-slug>/
    README.md    the writeup for that room
```

The slug is the room's TryHackMe URL name, lowercased and hyphenated (`picklerick` becomes `pickle-rick`).

## Notes on these writeups

- Flags and answers appear only for rooms I have finished, and they are mine, not copied.
- Commands are the ones I actually ran, with the target IP replaced where it would matter.
