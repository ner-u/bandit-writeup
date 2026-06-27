```bash
sshpass -f /path/to/passwd/banditx ssh banditx@bandit.labs.overthewire.org -p 2220
```

execute the command and then start up a login shell when it completes.
```bash
ssh destination -t 'command; bash -l
```

yank to clipboard: "+ y

# bandit1
see: ```ssh```

# bandit2
see: ```cat, grep, du```

# bandit3 
see: ```ls -a```

# bandit4
see: ```file```

# bandit5: 
see: ```find```

## chaining grep
```bash
grep -v "Permission denied" | grep -v "No such file"
```
why not use ```2>/dev/null``` to not show errors lol

# bandit6: 

I `cd`'d into `/`
then used the command

```bash
find . -size 33c -user bandit7 2>/dev/null
```

which returns

```
./etc/bandit_pass/bandit7
./var/lib/dpkg/info/bandit7.password
```

piping it with `xargs cat` returns

```bash
cat: ./etc/bandit_pass/bandit7: Permission denied
```
and the password

## extras
- 0< file.txt    # feed file as input (stdin)

- 1> file.txt    # save output to file (stdout, the 1 is optional)

- 2> file.txt    # save errors to file

- 2>/dev/null    # discard errors

- 2>&1           # merge stderr into stdout (& means "stream ID")

- cat 0< file.txt            # same as cat file.txt

grep "hello" 0< file.txt   # feed file as input

# bandit7: 
> "The password for the next level is stored in the file data.txt next to the word millionth"

from the hint I expected the file to be massive and so I checked

```bash
du data.txt -h 
```

which returns `4.0M    data.txt`

I thought that I'd just grep it directly

```bash
grep * -name "millionth"
```

which returns `grep: invalid max count`

(it's because UNIX sucks, that grep's pattern is `grep [PATTERN] [FILE...]`)

then I figured to just yank it from vim so I checked if it's exist
```bash
which vim
```

and it does.

unfortunately 

  ```bash
vim --version | grep clipboard 
```

returns `-`

then I resorted to nano with `C-w` and used mouse to yank it and it worked

Lastly I tried

```bash
cat * | grep millionth
```

which returns the answer

```
millionth       <password goes here>
```

# bandit8

```bash
sort -u *, uniq -u
```

ret all the lines 

this is due to

```       -u, --unique
              output only the first of lines with equal keys; with -c, check
              for strict ordering
```

only cmd that works

```bash
sort * | uniq -u
```

# bandit9
> "The password for the next level is stored in the file data.txt in one of the few human-readable strings, preceded by several ‘=’ characters."

see: strings

piped the result to grep to search for "==="

# bandit10
> "The password for the next level is stored in the file data.txt, which contains base64 encoded data"

# bandit11
> "The password for the next level is stored in the file data.txt, where all lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions"

I tried to check the man but didn't really find anything useful, though my hunch is that it's either strings or tr

googled about how to rotate words and got into what seems to be the answer

```bash
cat * | tr '[a-z]' '[n-za-m]'
```

did some digging and found out that it's a really common encryption method, but I digress.

turns out it's not the correct one given that it outputs `Ghe ...` instead of `The ...` and that it didn't work as a password for bandit12

what works

```bash
cat * | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

linux is a case sensitive operating system - a is not the same as A

# bandit12
> "The password for the next level is stored in the file data.txt, which is a hexdump of a file that has been repeatedly compressed. 
> For this level it may be useful to create a directory under /tmp in which you can work. Use mkdir with a hard to guess directory name. 
> Or better, use the command “mktemp -d”. Then copy the datafile using cp, and rename it using mv (read the manpages!)"

since it is a hexdump we can reverse it into a bin using

```bash
xxd -r 
```

but since it outputs into stdout > it into a file

```bash
*touch a.bin && xxd -r * | cat a.bin*
```

didn't work...

I forgot that since I have multiple files using a wildcard would be dangerous

touch a && xxd -r * > a 
[>> cmd * > file is dangerous. since the output is created first it ended up as part of the input (or other errs depend on the cmd)]

and then *mv a to a.bin*

repeat the decompress with 
- *gzip -d file.gz*, 
- *bzip2 -d whatever*, <- default ret file.out 
- *tar -xf file*, maybe -v for verbose. <- POSIX tar
[tar -v outputs the returned filename but piping it to file directly doesn't work (led to output file's manpage)]
okay cloud says that it should!

gzip doesn't accept files without/different file extensions unlike bzip2 and tar.

*mv*:  The shell expands the source wildcard to a list of files, and mv can only move multiple files into a single (existing) dir

google lied, gzip != gzip -d 

# bandit13
> "The password for the next level is stored in /etc/bandit_pass/bandit14 and can only be read by user bandit14. For this level, you don’t get the next password, but you get [a private SSH key that can be used to log into] the next level. Look at the commands that logged you into previous bandit levels, and find out how to use the key for this level."

*chmod o+r ** denied

I tried so hard to get the password in /etc/.. that I forgot to try ls in ~ which yields
*HINT sshkey.private*
both of which read readable

the content of the second file has some headers and newlines which I thought to be useless additions so I removed it, but it turns out that ssh -i's argument requires the key formatted like that and not as a literal string..

after I realized that I scp using
*scp -P 2220 bandit13@bandit.labs.overthewire.org:~/sshkey.private C:\*

but permission was denied in C, so I scp it to D instead

tried 
*ssh bandit14@bandit.labs.overthewire.org -p 2220 -i sshkey.private*
returned [It is required that your private key files are NOT accessible by others.]

tried to chmod several times until I realized that for some reason I can't do that in windows and with linux the drives are supposedly different (NTFS doesn't have unix permission) so I have to mv it

and it worked :)

note: you can actually do it inside bandit13 with
*ssh -i ~/sshkey.private bandit14@localhost -p 2220*
if only they didn't disable connecting from localhost...

# bandit14
> "The password for the next level can be retrieved by submitting the password of the current level to port 30000 on localhost."

I missed reading the level goal; assumed that I'm not the owner of the passkey therefore I should try to get its permission for other, but obviously, I couldn't do it since I am not a superuser.

whoami reveals 
bandit14
:/

then I tried poking around each command before delegating my conscious thought to Google, which points me to netcat

Since I misread the hint, I thought that I should sent the passkey to bandit15. nc's man says the syntax is
nc [-options] hostname port[s] [ports]

so bandit15@hostname doesn't work.
tried

echo 'MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS' | nc -w 5s 51.21.210.216 3000 <~~ being the ip address of bandit.labs.overthewire.org
returned
(UNKNOWN) [51.21.210.216] 3000 (?) : Connection timed out

finally read the desc and sent the password to localhost

cat /etc/bandit_pass/bandit14 | nc localhost 30000
Correct!

# bandit15
> "The password for the next level can be retrieved by submitting the password of the current level to port 30001 on localhost 
> using SSL/TLS encryption.
> 
> Helpful note: Getting “DONE”, “RENEGOTIATING” or “KEYUPDATE”? Read the “CONNECTED COMMANDS” section in the manpage."

current password is in ```/etc/bandit_pass/bandit15```

probbed the manpages for `nc` and `openssl`

found `s_client` that speaks SSL/TLS (a client?)

```
This  implements  a generic SSL/TLS client which can establish a transparent connection to a remote server speaking SSL/TLS. 
It's intended for testing purposes only and provides only rudimentary interface functionality 
but internally uses mostly all functionality of the OpenSSL ssl library.
```

using `--help` for `openssl s_client` reveals

```
host:port                  Where to connect; same as -connect option
-quiet                     No s_client output
```

```bash
cat /etc/bandit_pass/bandit15 | openssl s_client -connect localhost:30001 -quiet
```

```
Can't use SSL_get_servername
depth=0 CN = SnakeOil
verify error:num=18:self-signed certificate
verify return:1
depth=0 CN = SnakeOil
verify return:1
Correct!
kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx
```

without `-quiet` the output is 

```
--truncated--
read R BLOCK
DONE
```

NB: if not using cat, you can still input the pass directly

# bandit16

```bash
bandit16@bandit:~$ nmap localhost
```

retG

```
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-04-04 16:30 UTC
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00014s latency).
Not shown: 993 closed tcp ports (conn-refused)
PORT      STATE SERVICE
22/tcp    open  ssh
1111/tcp  open  lmsocialserver
1840/tcp  open  netopia-vo2
4321/tcp  open  rwhois
8000/tcp  open  http-alt
30000/tcp open  ndmps
50001/tcp open  unknown

Nmap done: 1 IP address (1 host up) scanned in 1.07 seconds
```

```bash
nmap localhost -p31000-32000
```

ret

```
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-04-04 16:55 UTC
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00011s latency).
Not shown: 996 closed tcp ports (conn-refused)
PORT      STATE SERVICE
31046/tcp open  unknown
31518/tcp open  unknown
31691/tcp open  unknown
31790/tcp open  unknown
31960/tcp open  unknown
```

Nmap done: 1 IP address (1 host up) scanned in 0.06 seconds
```

```bash
cat /etc/bandit_pass/bandit16 | openssl s_client -connect localhost:31046 -quiet
```

ret

```
4067F0F7FF7F0000:error:0A0000F4:SSL routines:ossl_statem_client_read_transition:unexpected message:../ssl/statem/statem_clnt.c:398
```


```bash
cat /etc/bandit_pass/bandit16 | openssl s_client -connect localhost:31790 -quiet
```

returns

```
Can't use SSL_get_servername
depth=0 CN = SnakeOil
verify error:num=18:self-signed certificate
verify return:1
depth=0 CN = SnakeOil
verify return:1
Correct!
-----BEGIN RSA PRIVATE KEY-----
<key>
-----END RSA PRIVATE KEY-----
```

# bandit17

with `diff *` returns
```bash
42c42
< x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO
---
> 390zFj2NETFVZkqYw8UEFdN6h40oGVtT
```

can't quite make sense of it

tried to poke around with sort and uniq (obv didn't work)

turns out either diff -c (show line num) or -s (side by side) reveals the answer

# bandit18

```bash
cd ~/bandit/ on my VM
scp -P 2220 bandit18@bandit.labs.overthewire.org:~/readme .
```

which reveals the pw

alternatively, execute commands with ssh

```bash
ssh -p 2220 bandit18@bandit.labs.overthewire.org ls
ssh -p 2220 bandit18@bandit.labs.overthewire.org cat readme
```

# bandit19
> To gain access to the next level, you should use the setuid binary in the homedirectory. Execute it without arguments to find out how to use it. The password for this level can be found in the usual place (/etc/bandit_pass), after you have used the setuid binary.

```bash
./*
```

returns

```
Run a command as another user.
  Example: ./bandit20-do whoami
```

so it's a more restricted version of `sudo` that only allows executing commands as bandit20

```bash
./* cat /etc/bandit_pass/bandit20
```
returns the password for bandit20

# bandit20

