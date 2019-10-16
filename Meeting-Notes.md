# Meeting Notes

As of 2019-09-19, we've started keeping meeting notes here in the
wiki.

## 2019-10-07 Frank/Karl sync-up re Okta, mwlib, and more.

* The new borders and background highlighting for comments are
  terrific.  Perfect.

* Frank spoke to Okta after the initial trial period expiration, and
  got from them a pointer to their (apparently unadvertised) dev
  gateway, which he's now drawing on.

* Do the initial Okta implementation (which looks to be pretty
  simple), document it, and check it with LfC.  It's possible they may
  need a slightly different way, but the basics of the integration
  should be as Okta recommended.

* Estmate effort needed to port mwlib from Python 2 to 3.  We
  discussed that option versus getting the Collections extension to
  work with Proton (the new rendering engine:
  https://phabricator.wikimedia.org/project/view/2960/).  It's not
  clear yet which route we should take, but getting a rough LOE for
  the mwlib upgrade is a good place to start.

* Implement Countries as Categories, with each country name in a
  proposal linking to the corresponding Category page for that
  country.  We may later also have special category-specific TOC
  pages, but this is independent of that.

## 2019-09-30 Frank/Karl sync-up re commenting system etc.

* Fix attachments links (it's an ansible problem), then contact
  MacFound devops to say that ansible configuration is now in a
  working state (though not in a final state, of course).

* Give TeamComments the standard MediaWiki extension documentation.

* Nest the blockquotes in the reply edit box.  (Done during call.)

* Put Permalink link up by the comment's header (where author+date
  are), but leave Reply/Edit/Delete down at the bottom of the comment.

* Change default height of Reply edit window from 150 to 300.

* When you refresh a page while a comment or reply is under way,
  you lose the text.  Frank will fix it so that when you get the "new
  comment has come in; would you like to refresh now?" box (that's not
  an exact quote, but hey, we all know which which notification box
  I'm talking about), clicking refresh there preserves any text in the
  comment edit window.  For any other kind of page refresh, there will
  be a warning about how you're about to lose that text, so you should
  go save it somewhere out-of-band now if you want to keep it.

* Confirmed that comments should not show up in PDF generation,
  and that this should be controlled from whoever is generating
  the comments tag (e.g., in sec_map, we'd wrap the comments tag 
  in a div with some attribute=noprint in it).

* We'll create our own wiki syntax cheat sheet (deriving from
  https://en.wikipedia.org/wiki/Help:Cheatsheet) that focuses on
  what's most important for our users.  Frank will supply the ansible
  hookup; Karl will supply the content.

* File an issue about double-checking security concerns re users
  inserting (or being blocked from inserting) arbitrary JS and whatnot
  via comments into pages that others load.  MediaWiki seems to
  protect in the right way against this, but we should take a closer
  look and make sure, so that it's safe to expand usage of this system
  beyond a trusted user base.

* Deploy the TeamComments improvements to prod ASAP.

* Get the rank scores into the wiki, in a first draft for Jeff and
  team to give feedback on.  Point out to Jeff et al that the scores
  will be visible to everyone, which may need to change at some point
  down the road.

## 2019-09-26 LfC / OTS meeting about next steps and roadmap.

Attendees: Chris Andreen, Keith Krellwitz, Jeff Ubois, Frank Duncan, Karl Fogel

* LfC will continue their dockerization and will contribute the docker
  configurations to the public `torque` project.  OTS will continue
  using Ansible for dev instance setup, and the Ansible config files
  may help inform the Docker config (or for that matter vice versa),
  but the two will be independent and maintained in parallel.  

  In practice, this is unlikely to be a dual-maintenance problem in
  practice because a) the configs track each other, b) they're not
  very complex, c) they don't change very often, and d) if something
  gets out-of-date or broken, it will be obvious very quickly and the
  solution will be easily at hand in the other config.

  Note that LfC got some of the configuration information
  [from the wiki itself](https://macfound.opentechstrategies.com/lfc/index.php/Special:Version)
  and will add information from Ansible to that mix as needed.

* Jeff has continued to update the FeatureRequests page in the wiki;
  Karl should check that periodically and migrate things into project
  management structure (e.g., issues, etc) as needed.

* Sorted out various questions about Okta integration.  Frank knows
  what to do.  Karl, who is typing this in from handwritten notes,
  didn't capture the details, but the basic picture seems to be that
  we'll start with authentication, and then we'll talk again about how
  to coordinate authorization via SimpleSAML and wiki roles (and we
  didn't anticipate any major problems with this).

  * Frank Notes: Continue along getting a working okta integration
    local to OTS side, so we know what we're talking about as we talk
    about with them.  Then investigate how users need to be federated,
    if at all, within mediawiki.

* OTS to explore whether it's possible to do faceted search in
  Mediawiki (is there a plugin?) in order to, essentially, treat the
  wiki pages as a spreadsheet or structured data store.

* In the Country fields (e.g., current country, future work country,
  etc), make the values be links to per-country Category pages that
  show all the proposals that are associated (via *any* of those
  country fields) with that country.

  Furthermore, look for other fields whose values are likewise
  restricted to some kind of controlled vocabulary and determine
  whether it makes sense to do a similar thing with them.

  * Frank Notes: This relates to the previous faceted search,
    but there are extensions that allow multi category search,
    and it seems like most of the queries are rigorously defined
    in terms of those categories: "I want clean water proposals
    related to India"

* Some discussion of the benefits and costs of iterative development,
  and the possibility that continuing these tight high-touch feedback
  cycles -- and the unexpected enhancements and features they
  sometimes lead to -- may require some reshaping of the SOW.  There
  was no need to reach any conclusions about that today, so we didn't,
  (and hey, such conclusions wouldn't go in a public wiki anyway), but
  this item is just to note that we talked about it.

* Karl to send email to Chris and Keith about possibility of
  piggybacking on the CSV data-cleaning code for analytics purposes.
  For example, we produce a final CSV (conceptually, it's the result
  of a "join"), and it might be easier for them to do analytics on
  that final CSV than on any of the input CSVs.

* Frank Notes: API is a big unknown.  But, it looks like it's going
  to be important to do.  Things that were listed during meeting that
  are open questions

  * Data authorization management is a large concern
  * Who houses the data?  mediawiki certainly can, but if it isn't
    then maybe instead of pulling from csvs, it should pull from
    a database?
  * The different consumers of the API don't have rigorous requirements
    with how they are going to use it, and what information they
    need to have, or even can have.

  In that email, also mention the possibility of renaming the MacFound
  repository to something that reflects LfC (not sure anyone cares one
  way or the other, but it's worth asking).

  Also, mention Zulip chat channel availability for real-time
  conversation.

  Send this email to the MacFound `devops` _{AT}_ `macfound.org`
  address.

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
