# 0.5
**use UTC datetimes in repliers.py**

## IMPROVED
- Performance improvements. Mail date now gets correctly checked before everything else. autoreply also now remembers the time from the last mail check and dismisses all entries older than 24 hours. This date range could be tighter, but there could be mails left unanswered on slow mail servers.

## CHANGES
- Everything is now in UTC timezone. It was complicated calculating back and forth, because message dates were timezone aware. Everything gets converted to UTC now. Check your datetime in repliers.py and convert to UTC accordingly


# 0.421
## CHANGED
- Better error handling, reconnect on Imap Errors

# 0.42
## CHANGED
- Fixed possible memory leak with ram-ignorelist for message ids. This is now limited to 500 entries, and only recent entries from database will be added to it. Before the fix, the list was allowed to grow indefinitely. If you use remember-mode and get more than 500 mails per day, you could increase this setting. You find it at line 290.


# 0.41
## CHANGED
- Performance improvements: autoreply now only fetches mails from since today minus 24 hours. This should make "remember" mode a lot more performant on long runtimes.


# 0.4
## ETC:
- Major code cleanup, almost completely new written

## FIXED
- Fixed: Timezones were not recognized in mail date checks

## NEW FEATURES
- Introduced "remember" mode. Set "mode": "remember" in repliers.py. In this mode, emails will NOT be marked as "replied". Instead, autoreply remembers the corresponding messageids. This is way slower than "reply" (default setting). Use this, if you still want to keep track of the replied emails you got during your out-of-office. Keep in mind, this could get slow, as there is no possibility to tell imap which mails to fetch. autoreplyer will always fetch all (unanswered, unread) mails and loop through them. Everytime. On remember mode, minimum refresh rate is 30 seconds.

- Introduced "debug" key. Leave it at "False", it will spam your console otherwise

## CHANGED:
- Changed handling of old messages on autoreply startup. Autoreply won't answer to messages now, that are older than launch time minus 5 minutes. The default behaviour before, replying to every unanswered email within date range was a) dangerous and b) not feasable with "remember" mode. If you want to change this back, the old setting is still commented out at line 119 of autoreplyer.py