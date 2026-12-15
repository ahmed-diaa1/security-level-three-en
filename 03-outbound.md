# 3 Outbound connections: who is talking to whom

All the auditing in the first level was about what listens, and the second question is what leaves. A compromised machine usually sends rather than receives.  

## The difference

Listening is a door open towards you. Outbound is a program on your machine talking to a server outside, and the second is more dangerous because it leaves no open door for you to find.  

## The lab

### Step 1: list live connections with their program

```
ss -tp | head -4
```

`-p` adds the program name and its process number.  

Real output:  

```
State Recv-Q Send-Q           Local Address:Port            Peer Address:Port Process
ESTAB 0      0      [::ffff:172.20.189.127]:http-alt [::ffff:172.20.0.1]:52510 users:(("agent-exec-serv",pid=815,fd=6))
```

What this proves: you can name the program behind every connection, and that is the most important column in an investigation.  

### Step 2: understand what counts as strange

Not every outbound connection is a problem. The problem is a connection from a program you do not know, a repeating connection to a name you do not know, or a connection running while nobody is using the machine.  

What this proves: the check does not tell you clean or infected, it tells you what is there so you can judge.  

### Step 3: tie the connection to a program on disk

```
ls -l /proc/815/exe
```

What this proves: the process number leads you to the file it ran from, and a binary in a strange place like `/tmp` is a large question.  

## What will differ on your machine

The program names and the numbers. What stays is tying each connection to a program and a path.  

## Something that makes a difference

Find an outbound connection you do not recognise and do not kill it at once. Take a snapshot of the connections and processes first, because killing it erases the evidence.  
