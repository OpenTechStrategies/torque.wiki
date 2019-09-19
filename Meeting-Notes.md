# Meeting Notes

As of 2019-09-19, we've started keeping meeting notes here in the
wiki.

## 2019-09-19 Frank/Karl sync-up about commenting system, etc.

### Decisions about commenting system

We'll fork the "Comments" plugin (see the
[evaluation of MediaWiki commenting plugins](https://github.com/OpenTechStrategies/torque/wiki/Comments-Evaluation))
and make the following changes to it:

* Have a clear separator before the comments section begins

  Have a header that says "Comments", but only have that
  header present if comments are actually enabled.

* Runtime config option to toggle comments on/off.

* Distinctive visual appearance for comments area
  Use a background like the Wildcard Choices box has.

* Authz: Who views/writes comments?

  Out-of-the-box, there are perms around posting comments, putting
  links into comments one posts, and deleting others' comments.

  But we need view/no-view authz control too.

* Be able to delete one's own comment.

  If it has no replies, just delete it.  If it has replies, replace it
  with a short anonymous comment that just says "a comment was 
  deleted" or something like that, and the orphaned replies can remain
  as replies.

* Be able to post-facto edit one's own comment.

  Would be nice to have this, if it's not a huge lift.
  If it's a ton of work, put it off for now, though.

* Get rid of the sort-by option at the top.

  Just use chronological order.

  We may revisit the idea of doing reverse-chronological for the
  thread-top-level ordering while regular chronological for the
  replies underneath that top level.  But for now, let's just go with
  chronological for everything, because that handles everything
  correctly by default.

* Get rid of the scoring upvote/downvote arrows.

* Get rid of the missing-person pictures.

  This may spur some other design changes, and that's okay.

* Get rid of the "ignore" icon (the red "Ø" symbol)

* Timestamps like "16 September 2019, at 19:11" (not "37 minutes ago").

* Enable auto-refresh by default

  And get rid of the  "enable/pause comment auto-refresher" link at
  the top of the comments section.  Also, don't auto-jump to #end when
  a new comment appears.  A good option is to do the GitHub-style
  "2 new comments have appeared since you last refreshed. Refresh now?"
  thing.

* Use constant nesting level for all replies.  

  Quote original message, with angle brackets, and link to original
  message.

* Permalink jump should style-highlight target.

  When someone clicks on a comment permalink, not only take them to
  that comment but highlight around it (red box) so that it's clear
  exactly what comment they went to.

### Rename our custom plugins; update their DB table names, etc.

* PickSome (Wildcard / pick-two)
* SimpleWatch (Favorites)
* TeamComments (our fork of Comments)

### Back-end improvements to PickSome

* Configurablize the number 2

* i18n-ize
