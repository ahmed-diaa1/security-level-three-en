# 2 Reading logs fast

A long log is not a problem once you know how to ask it a specific question, and the tools you need are on any Linux.  

The idea is to turn a large text file into a number, and the number is what tells you whether something is odd.  

## The four commands

`grep` searches a pattern, `cut` takes a column, `sort` orders, and `uniq -c` counts duplicates. Together they answer questions across millions of lines in a second.  

## The lab

### Step 1: find the size of the log

```
wc -l /var/log/dpkg.log
grep -c " install " /var/log/dpkg.log
```

Real output:  

```
13274 /var/log/dpkg.log
1399
```

What this proves: 1399 installs across 13 thousand lines, and that number is what you compare later.  

A sudden jump in that number in one day means someone installed a lot of packages, which is a question worth asking.  

### Step 2: ask a specific question

```
grep " install " /var/log/dpkg.log | awk '{print $4}' | sort | uniq -c | sort -rn | head -5
```

`$4` is the fourth column, the package name.  

What this proves: you can find the most frequently installed packages, and a name you do not recognise repeating is the first question.  

### Step 3: see what happened at a given time

```
grep "^2026-12-12" /var/log/dpkg.log | head -3
```

Real output:  

```
2026-12-12 03:07:56 trigproc man-db:amd64 2.10.2-1 <none>
2026-12-12 03:07:56 status half-configured man-db:amd64 2.10.2-1
2026-12-12 03:07:56 status installed man-db:amd64 2.10.2-1
```

What this proves: the date at the start of the line lets you pin the search to a day, which is the most useful thing in an investigation because an incident has a time.  

### Step 4: know the log is not complete

That file records installs only. Logins are in another file and services in a third.  

What this proves: the right question starts with another question, who logs this and where. Whoever searches one file and reports nothing was probably searching the wrong file.  

## Wrong ideas

A big log means a problem. Size grows with time naturally, and the change in rate is what matters.  

No lines means no incident. No lines means the file you opened holds nothing, and the other files were never opened.  

## What will differ on your machine

The file names and the counts. What stays is asking a specific question and counting the answer.  

## Something that makes a difference

Record the line counts of the important logs every week. When a number moves suddenly you will already know, without going looking.  
