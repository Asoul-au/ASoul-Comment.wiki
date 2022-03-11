## Notice

This project is still at its very early age, be careful cause the document might have delay from the main repo.

### Comment Query:

Base URL looks like this:

```
GET https://api.asoul-au.live/comment?uid=233&cid=233
```

There are two options here:

1. `uid`: this refers to a unique id(`int` type) to the user, the same to bilibili's rule
    > You'll be able to loacate this person by adding `https://space.bilibili.com/{uid}` and reach this person's bilibili page
2. `cid`: short for `comment id`(`int` type), a unique id for each comment.


***Query options:***
1. `uid` presents: the API server will return all comments from this user in the database
    > example: `GET https://api.asoul-au.live/comment?uid=233` -> ALL comments from person `233`
2. `cid` presents: but `cid=233`, will return a random comment
3. `cid` presents, but not `233`, will return the comment `cid` is pointing at.

Here's what a comment result looks like:

```
{
"result":
[
{"ID":_int,
 "AVID":int,
 "USERNAME":string,
 "USERID":int,
 "DATE":int(unix style),
 "LIKE":int,
 "FAN_TYPE":string,
 "FAN_LEVEL":int,
 "CONTENT":string,
 "CONTENTTYPE":int}
],
[...]
}
```

***Details about result***

* avid: refers to the video it is commenting on, accesssable using `https://www.bilibili.com/video/av{avid}`
    > in some case, this is a dynamic, see `content_type` option, in that case, try this link: `https://t.bilibili.com/{avid}`
* DATE: a ctime int, uses unix encoding
* FAN_TYPE: the fan label the user is using when commenting, usually a string with chinese(UTF-8)
* CONTENT: the real string that stores the comment, there might be links or faces(outside Unicode), potential XSS risk, take notice
* CONTENT_TYPE: default to 0, but if it's a comment under dynamics, then it's 1.

### Video Query:
Base URL looks like this:

```
GET https://api.asoul-au.live/video?id=233
```
-> Returns a random video link

### "Dynamic" Query:

Base URL looks like this:

```
GET https://api.asoul-au.live/dynamics?id=233
```
-> Returns a random dynamic link

