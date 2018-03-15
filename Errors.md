# Errors
Described are errors I just get too much, so if you experience one there's probably already someone who experienced it, if not - feel free to contact me.

## Installation
**Okay, okay, okay.** Let's try not to panic. *internal screaming intensifies.*

This should not happen, not at all. This could be, because you used a distribution I haven't tested or some odd configuration. This can happen and an installation tool has a lot of edge cases, but we can solve that. No worries. Just send an **screenshot** or **your terminal output** to me and we can find a solution. So that no one else has to experience it.

## Django
1. I get an `400 - Bad Request` - this is your fault. You filthy programmer!
    - Not really. This is not a problem of mine, but something in django's own design
    - How do we solve that problem? Head over to `panel/local.py` and add your domain to `ALLOWED_HOSTS`
    - `supervisorctl restart hawthorne`
    - Profit.

2. I get `cannot connect to MySQL database`
    - Is your `password` correct?
    - Is your `username` correct?
    - Is your MySQL server accessed remotely?
        - If so: is `bind` correctly configured? [Hint!](https://stackoverflow.com/a/21627550/9077988)
        - If so: does the user have actually access from the outside? [Hint!](https://stackoverflow.com/a/16288118/9077988)

3. I get an `500` Error - *welp!* **NOT YET IMPLEMENTED - JUST CONTACT ME - WE WILL FIGURE THIS OUT**
    - something like this does not really help, but I can actually help! Do as it follows and **then** contact me.
    - `hawthorne report`
    - This is something that is super fancy and automated. You will get an identifier. When talking to me: *first: give me this identifier.* - Then we can talk.
    - What does this ID tell you? Well quite something. Your system and distro - your past 100 lines in your log - Django and Python version.

## Toolchain
Okay this should not happen at all. Did you check that you typed the correct command? If so send an screenshot over to me at *GitHub*, *Discord* or *E-Mail* and we will figure something out.

## Supervisor
- does supervisor know the correct directory?
- does supervisor know the correct executable?
- is the config in `/etc/supervisor/conf.d/`?
- have you actually run: `supervisorctl reread` and `supervisorctl update`
- did you update the supervisor config file, but nothing changed? Did you forget to run `supervisorctl update`?

## If there's anything new I will add it. Yay.

## I AM ANGRY AND I HATE YOU, BECAUSE I AM IMPATIENT AND CANNOT READ!
*This is understandable.*

Want to insult me? `insult@indietyp.com`

Want to give constructive criticism or ideas? `me@indietyp.com`


## Found something, want it to be added?
Ping me. I am here.