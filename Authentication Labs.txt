# Authentication Vulnerabilities Notes

## Info

**Vulnerabilities in password-based login**

https://portswigger.net/web-security/authentication/password-based

---

# Authentication Vulnerability Summary

otherwise u can go down to study each lab in detail

---

## FULL WALK THROUGH

### User name Enumeration

#### 1)

```text
invalid User name / invalid password
```

→ grep match

#### 2)

```text
invalid Username or password.
invalid Username or password
```

→ grep extract (error massage)

#### 3)

```text
invalid Username or password
```

→ depending on response time

set a long password so the valid user name will take time to process

---

### User Rate Limit

#### 1)

```http
X-Forwarded-for : 127.0.0.$1$
```

(check other headers in picture)

#### 2)

```text
Ip counter reset after a successful login
```

(don't forget to set concurrent threads=1)

#### 3)

```text
multiple passwords guessing with a single request
```

(only when its json format so we can use array)

---

### Account Locking

Blocking user Account from login for a period of time

prevent brute force attacks on a specific account

but u can do:

#### 1)

user enumerating

(suppose they block us after 3rd attempt so we will try like 4 login attempts for each user, the valid user will show a massage that he got blocked.)

#### 2)

credential stuffing attack

---

# Vulnerabilities in password-based authentication

---

## Username enumeration via different responses

when login with wrong username and password the page shows:

```text
invalid username
```

so we brute force and obtain the name by:

1. response length differ with other responses
2. using grep-match add "invalid username"

and on result u can see the one who is not flaged

```text
flaged -> "invalid username" = 1 coloumn
```

when login using that name with wrong password the page shows:

```text
invalid password
```

so we brute force and get the correct password through:

* status code column 302
* or using grep-match

---

## Username enumeration via subtly different responses

here when login with wrong username and password they give us:

```text
invalid username or password.
```

regardless of that the username is correct or password is correct.

but sometimes they make a mistake when output the string like:

```text
invalid username or password
```

or

```text
Wrong username and password
```

so we have two ways to get the correct username and password:

### 1)

get all strings:

```text
invalid username and password.
```

for all responses and find the one that differ means the valid username

using:

```text
grep-extract
```

then u will use that valid username and initiate a password brute force attack

### 2)

by response time

bc some devs creat a code that checks for the password if its correct when username is valid

so that code is gonna run only when that username is valid

which mean the response time is gonna increase

also to increase it we will let the password be very long like:

```text
50-100 password length
```

then u will use that valid username and initiate a password brute force attack

> *the second way is going to use it on the next lab*

---

## Username enumeration via response timing

we are going to use the second way that explained previously

but notice that the response give use a string:

```text
You have made too many incorrect login attempts.
Please try again in 30 minute(s).
```

looks there is a rate limit brute force protection

we can bypass rate limit protection using some headers

(on the folder look at the pic)

one of them called:

```http
X-Forwarded-For
```

### What is X-Forwarded-For?

The X-Forwarded-For (XFF) header is an HTTP request header used to identify the original client’s IP address when the request passes through one or more proxies, load balancers, or CDNs.

### Why it exists

Normally, a web server only sees the IP address of the last proxy that forwarded the request.

X-Forwarded-For preserves the real client IP so backend services can know who actually made the request.

so this header have our Ip address which explain the fact that how rate limit protection prevent us to have more attempts on it

so we will replace its value each time so we will broke its protection

every time one of the ip's request

### Attack Setup

we use a pitchfork payload attack

```http
X-forwarded-header: 127.0.0.$1$
```

numbers payload type:

```text
2 - 103
```

username:

```text
$name$
```

our user brute force payload

we can get that valid username by finding those with high response time

then using that username and x-forwarded and password to brute force again using pitchfork

the one with status code:

```text
302
```

is the correct password

---

## Broken brute-force protection, IP block

we look at the brute protection behavior:

we saw that the protection have a counter that block the user's Ip after trying to login 3 times not successfully

means on the fourth try

but when login successfully on fourth try they reset the Ip counter

### MEANS

```text
ip counter reset when login successfully
```

so we wanna create a word list that has:

```text
wiener
carlos
```

and repeating them as long as password length

also we wanna create a password list that:

contain both:

* the password list given by PortSwigger
* wiener password

and let these wordlist have like:

```text
first line = wiener
second line = password list value
```

and so on

we will use Burp Suite Intruder and use:

```text
Pitchfork Attack
```

and then choose both two wordlists and attack

search for:

```text
Status Code = 302
```

for carlos user

```text
username : carlos
password : 123456789
```

---

## Username enumeration via account lock

account lock protection helps prevent brute force attacks on a specific user account

by limiting the number of login attempts

but account lock can't prevent:

### 1- credential stuffing attacks

taking credentials:

```text
(users/emails , passwords)
```

from a website and using it on another website

because u know people usually use the same credentials on all websites

so account lock cannot prevent this attack because attacker use:

```text
Pitchfork Attack
```

which means:

for each user he will try one or two login attempts

```text
username -> password
```

so he will not exceed the limit that will lock account

### 2- username enumeration

we can enumerate usernames by knowing the fact that if u exceed the limit of attempts on valid users it will lock their account

but on invalid users there is no account lock

because they are not exist

so we can make a brute force attack that exceed login attempts for each user

and then see which user was affected by account lock protection

### Lab Walkthrough

in this lab after user enumerating u found:

```text
valid username = ajax
```

then we want to know his password

to be honest this solution confused me but I'll explain it later

now you're gonna password brute force attack and use the provided password list and ajax username

if u start the attack:

u will see different responses with different errors like:

```text
invalid username or password
```

```text
you have made more login-attempts try after 1 minute
```

also there is one that has no error

so how u gonna find it?

u will use:

```text
grep-extract
```

and add place where error massage happen

then start attack

u will notice one of them has no error massage

which mean that's the correct password

wait 1 minute then use:

```text
username : ajax
password : master
```

---

