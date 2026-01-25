# Walkthrough

## Notes

Technologies:
- Ubuntu
- php
- nginx
- OpenResty 1.21.4.1

- There are public and private posts so one flag is probably revealed by accessing some user's private posts. (**confirmed**)

- The button 'Submit query' in both sign in and sign up forms seems like an invitation for some SQLi. (**not necessary**)

- deleting a post requires an id (e.g. 1679091c5a880faf6fb5e6087eb1b2dc) (**confirmed flag**)

- credential stuffing is possible, getting admin credentials probably reveals a flag (**not necessary**)
    - usernames are all lowercase
        - admin exists
        - user exists
    - wordlists tried:
        - 10k-most-common.txt (admin)
        - 10-million-password-list-top-10000.txt (admin)
        - 10-million-password-list-top-100000.txt (admin)

- CSRF?
    - create posts
    - edit posts
    - change username
    - change password

- SQLi (**not necessary**)
    - url parameters
        - message
    - create post form
        - title
        - body
    - edit post form (tested)
        - title
        - body
    - sign in form (tested)
        - username
        - password
    - settings / my account
        - username
        - password
- cookies are of form: id:eccbc87e4b5ce2fe28308fd9f2a7baf3
    - the cookie for the first added user doesn't change between ctf sessions
    - hash of the id? id=3? (**confirmed, md5**)

- XSS
    - message url parameter (tested)
    - title & body (edit form) (tested)
    - title & body (create form) (tested)
    - username field (settings)
        - **javascript runs on homepage**
        - **html renders on homepage**

## Flag 0

This flag is the same as the flag 5 but with the account "user" with id=2. Passing md5_hash(2) as the value of the "id" cookie gets us authenticated as "user" and the flag is on the home page.

The flag is also the password for the account.

```
^FLAG^0ce6b5a15**hidden**$FLAG$
```

---

## Flag 1

The posts are indexed poorly and the flag is revealed simply by accessing a private post in /index.php?page=view.php&id=2

```
^FLAG^31641a91c**hidden**$FLAG$
```

---

## Flag 2

The form for creating posts has a hidden input field with name="user_id". Changing the value allows the user to create posts for another user and doing so reveals the flag.

```
^FLAG^71e7ed4e4**hidden**$FLAG$
```

---

## Flag 3

For this flag you have to either get the hint for the flag or fuzz a lot of post ids. The flag is in the body of a post with a relatively high id.

GET /index.php?page=view.php&id=high_id

```
^FLAG^abcabda91**hidden**$FLAG$
```

---

## Flag 4

This is another broken access control and unsecure serialization flag. Editing another user's post by changing the id parameter in /index.php?page=edit.php&id=4 reveals the flag.

```
^FLAG^85d6b9339**hidden**$FLAG$
```

---

## Flag 5

Getting the admin account is all about poor session handling. The cookie "id" is just the md5 hash of the user id. Admin account id is md5_hash(1) so passing that value to the session cookie reveals the flag.

The flag is also the password for the admin account.

```
^FLAG^741f77ca0**hidden**$FLAG$
```

---

## Flag 6

Deleting another user's post reveals the final flag. The post id is leaked when intercepting a request to delete a post at /index.php?page=delete.php&id=. The request can then be dropped and remade with another user to get the flag. 

```
^FLAG^b18a71cdf**hidden**$FLAG$
```

---
