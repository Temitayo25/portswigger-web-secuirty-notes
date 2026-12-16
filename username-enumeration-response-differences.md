# Username Enumeration via Different Responses

**Category:** Authentication  
**Level:** Apprentice

## The vulnerability

This lab's login form responds slightly differently depending on whether a submitted username exists, even though the login itself always fails for a wrong password. That difference, in response length, status code, or error wording, lets an attacker work out which usernames are valid without ever logging in.

This matters because once an attacker has a confirmed valid username, they only need to guess the password, which cuts the problem in half. A login form should give identical responses whether the username or the password was wrong, so neither can be enumerated this way.

## My approach

1. I opened the login page and opened the username and password fields in separate tabs, so I could keep track of what I was testing.
2. I submitted a deliberately wrong username and password, and captured the request in Burp Suite's HTTP history.
3. In the HTTP history, I found the login `POST` request, highlighted the username parameter, and sent the request to **Burp Intruder**.
4. In Intruder, I confirmed the username parameter was marked as the payload position, and set the attack type to **Sniper** (one parameter varied at a time).
5. I loaded my candidate username list as a **Simple list** payload and started the attack.
6. I compared the responses across all the attempted usernames. One of them stood out with a different response length and/or a different message from all the others, even though every attempt still "failed" to log in. That difference marked it as a valid, existing username.
7. With a confirmed valid username in hand, I repeated the same process against the password parameter, this time varying passwords against that one username, until a response again stood out from the rest.

## Why it works

The application's backend most likely checks the username first. If the username doesn't exist, it returns one response. If the username exists but the password is wrong, it does a bit more work (such as checking a password hash) before failing, which shows up as a measurable difference, whether that's a longer response, a different error message, or a slightly slower reply.

## Fix

- Return an identical response (same status code, same message, same approximate timing) for "wrong username" and "wrong password" failures. The message should just say something generic like "Invalid username or password."
- Avoid timing differences between the two cases, since a backend that does extra work only when the username is valid can still be detected through response time alone.
- Rate-limit and monitor login attempts, since enumeration and credential stuffing both rely on being able to try many usernames or passwords quickly.

## Tools used

Burp Suite Community Edition (HTTP history, Intruder with Sniper attack type and a simple list payload).
