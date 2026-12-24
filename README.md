# TryHackMe Labs

My writeups for TryHackMe rooms, one folder per room.

Each folder holds the writeup for that room: what the room covers, the steps I took in order, the commands I actually ran, and what I learned. I write them up after finishing the room, so a folder with only the template in it is a room I have not written up yet.

## Labs

| Room | Difficulty | Date | Status | Writeup |
| --- | --- | --- | --- | --- |
| [Pickle Rick](https://tryhackme.com/room/picklerick) | Easy | not recorded | Complete | [labs/pickle-rick](labs/pickle-rick/) |
| [RootMe](https://tryhackme.com/room/rrootme) | not listed | not recorded | Complete | [labs/rootme](labs/rootme/) |
| [Brooklyn Nine Nine](https://tryhackme.com/room/brooklynninenine) | not listed | not recorded | Complete | [labs/brooklyn-nine-nine](labs/brooklyn-nine-nine/) |
| [Brute It](https://tryhackme.com/room/bruteit) | Easy | 2026-12-19 | Complete | [labs/brute-it](labs/brute-it/) |
| [Neighbour](https://tryhackme.com/room/neighbour) | Easy | 2026-12-24 | Complete | [labs/neighbour](labs/neighbour/) |
| [TakeOver](https://tryhackme.com/room/takeover) | Easy | 2026-12-24 | Complete | [labs/takeover](labs/takeover/) |
| [Corridor](https://tryhackme.com/room/corridor) | Easy | 2026-12-24 | Complete | [labs/corridor](labs/corridor/) |

`Status` is `Complete` when the writeup is written, and `Template only` when the folder is a placeholder with no walkthrough in it yet. `Difficulty` is filled in where the room page shows a rating, and reads `not listed` where it does not.

## Structure

```
labs/
  <room-slug>/
    README.md    the writeup for that room
    images/      the screenshots it uses
```

The slug is the room's name, lowercased and hyphenated (`picklerick` becomes `pickle-rick`, `RootMe` becomes `rootme`).

## Notes on these writeups

- Commands are the ones I actually ran, kept as I ran them.
- Flags are blocked out in the screenshots, the same way they were in the original writeup.
