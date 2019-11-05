# Meeting Notes

As of 2019-09-19, we've started keeping meeting notes here in the
wiki.

## 2019-11-04 Frank/Karl sync-up re very near-term development.

Agenda and known todo items (from the "Wiki input from Cecilia" thread):

* Okta: How do we get to Scenario Two (as described [here](https://github.com/OpenTechStrategies/torque/blob/master/DESIGN.md#authentication-authorization-and-okta)?

  Tomorrow morning (2019-11-05) Frank will try using the setup Keith
  suggested, and report back to Keith, and hopefully it'll all work.
  If it doesn't, he'll work with Keith to figure out what's needed.

* In Snapshot box, show "Rank" and "Total Score" fields from the "Evaluation" section.

  Frank will do.  This is easy.

* In left side nav, rename PickSome to "Pick Wild Cards" or "Select Wild Cards".

  We will make it a configurable string that we document and declare.
  Specifically, the "Some" in "PickSome" will be treated as the thing
  that needs configuring here.  We'll just do a partial generalization
  at this point, and not carry it to the fully general point (in which
  the DB table stops being named "PickSome" and instead there are
  multiple tables each named after the thing being picked, or else a
  new column in the DB; and an array of configuration options; etc),
  BUT, Frank will file an issue about the remaining generalization
  work that would, in an ideal world, be done.

* Ensure there are Top 100 and a Second 100 TOC pages.

  This is already on Frank's list for right after Okta, so will get
  done ASAP.

* Make proposals from Top 100 not selectable as Wild Card picks?

  The most common way to do this is to provide a callback function
  that asks "Is this page valid?".  That callback function could
  either consult a list of valid pages (or for that matter of invalid
  pages), or it could actually parse the page and look for whether the
  page's "Total Score" field is in a certain range.  We'll probably do
  the first way, because it's easy and straightforward.

  This is on the list for after Okta and after the item directly above
  this one.  Frank says should be done by Friday.

* Change the title of the "Evaluation" section to "Peer to Peer Review".

  Frank, this is new, that is, from after our phone call tonight.  I added it here after
  seeing it on the
  [Feature Requests](https://macfound.opentechstrategies.com/lfc/index.php/FeatureRequests)
  page (and removed it from there).  I figured it should be pretty easy :-).

* Please check the "UI fixes and updates" section on [Feature Requests](https://macfound.opentechstrategies.com/lfc/index.php/FeatureRequests).

  This is also new, from after our phone call tonight.  It is lower priority than
  everything else above.  Basically, there are a number of buglets described in the
  "UI fixes and updates" section on the
  [Feature Requests](https://macfound.opentechstrategies.com/lfc/index.php/FeatureRequests)
  page.  We should see which ones still reproduce and fix them (or add a comment explaining
  why either it's not a bug or we shouldn't prioritize fixing it right now).

  For now, please mark items as fixed (or otherwise handled) on that page, but don't
  remove items.  I'll remove them after making sure LfC is aware of what's fixed and
  what's not.

## 2019-10-30 Frank/Karl sync-up re near-term development.

* Data load for the Judge Reviews

  Done and looks good.  Yay.

* Okta SimpleSAML integration.

  Highest priority right now.  Frank is debugging a loop-loop problem
  between Okta and MediaWiki's SAML.  We will check in tomorrow to see
  how debugging is going.

* Categorizing by Regions.  Createing Tables of Contents for Top 100, Bottom 100, by Topic, by SDG, by Location.

  Deferred until Okta integration is done.  These things are not
  expected to be hard, as they're basically the same as things we've
  already done with other data fields.

* Production Server setup

  Karl has started a thread on infra about doing this in an
  ansibilized way, and doing the initial configuration such that
  future expansion (i.e., other partners with their own wikis) is
  possible.

* [Issue #10](https://github.com/opentechstrategies/torque/issues/10): deletion of associated comments when a page gets deleted

  Agreed to defer; not urgent.

* Flask App TorqueData project start

  Will start after Board features are done and deployed to production.

## 2019-10-24 LfC/OTS sync-up re everything.

### First, an overview of the kinds of data we have.

1. **Peer-to-peer judging data**.  This is both quantative and
   qualitative, and we have it all already (though perhaps we'll get a
   minor update of the data at some point, as stragglers come in).

2. **Wise Heads evaluational panel data**.  Also both quantitative and
   qualitative.  We don't have it yet (?), at least not all of it.

3. **Technical Review data**.  Mostly qualitative prose, but there's
   one semi-qualitative "red/yellow/green overall good feeling"
   indicator, which we'll want to display a nice way with like a
   red/yellow/green solid circle or something.  We also don't have
   this data yet because, obviously, Technical Review hasn't happened
   yet.

### Schedule of what's coming and how we'll support it.

Judging process will be done soon -- was supposed to be this week,
might take a bit longer.  We already have most of the data (it's in
P2P-review-data-20190929-for-OTS-copy.csv.asc, by the way).

Wildcard Review is scheduled for 12-26 November.  We should assume it
will be those dates, although in practice it may be delayed a bit if
the completion of the peer-to-peer judging is delayed.

What we need for Wildcard Review:

1. Okta finished and in production.

   Hopefully we will get from Okta a field saying whether a given
   logged-in person is a Board Member, or a Staff Member, etc.  Since
   all Board Members are participating in Wildcard Review, we don't
   need an explicit whitelist for them: if this user is a Board
   Member, then they get the Board Member view of the wiki.

   With Staff Members it's a little more complicated: since not all
   staff will be working in the system, we will need to whitelist the
   ones that are.  So for staff, the test is "Does Okta say this is a
   staff member *and* is this person on the staff whitelist?"

2. De-slushing: Refresh the wiki so that just the top 200 proposals
   are in it, one TOC page for 1-100, and another TOC for 101-200.
   (After this process is all done, we'll put the slush pile back, and
   staff will let us know when it's time to do that.)

Technical Review comes after Wildcard Review.  For Technical Review,
we have a new single TOC with just the final 120 proposals: the
original top 100, plus the 20 picks -- 2 per Board Member -- from
101-200.  The remaining 80 are still in the wiki, but they're not
listed on this new TOC page.

Tech Reviewers (TRs) do not log in to the wiki.  They're sending in
their materia via a separate system, and we'll get it in a CSV, which
we will incorporate into our data pipeline and thence into the
proposal pages.  There is 1 TR per proposal.  Although the TR's name
will be in the CSV, we shouldn't include the name in the wiki page.

### Handling authorization. 

The Board deliberates in private with staff (or at least all staff who
have access to the wiki in the first place).  So, comments are visible
to both board members and staff members.

No Technical Reviewers will be logging in.

So, authz needs for next will be completed when Okta integration is
completed.  The bigger core-database-API work can go on in parallel.
It will support more sophisticated authz, and we'll have to discuss
that some more, but that doesn't need to be implemented for Wildcard
Review or Technical Review.

### Integration of judges's scores and comments.

Judges trait scoring is in `P2P-review-data-20190929-for-OTS-copy.csv`
(which is now stored encrypted in our private bigdata area).

There are four traits, each of which is evaluated independently, per
proposal, by 5 judges:

* Impactful
* Evidence-based
* Feasible
* Durable

We should present them more or less the way the old wiki did (see
some
[examples here](https://macfound.opentechstrategies.com/mwiki/index.php/Semi-finalists)).
That is, on given proposal, display the total all-traits normalized
score (`SumOfScoresNormalized`), then each trait's normalized score by
trait (`TraitScoreNormalized`) either summed or averaged across all
the judges (not sure which -- ask LfC), and then all the judge's
comments for that trait (list ``TraitJudgeComment` under each trait)
anonymously.

Thus the columns we really care about in in that spreadsheet are going
to be:

* `Application #`
* `OverallScoreRankNormalized` (rank this proposal is in when you look at its `SumOfScoresNormalized`)
* `SumOfScoresNormalized`
* `TraitScoreNormalized`
* `TraitJudgeComment`
* `Trait`

(Note we can ignore all the non-normalized scores: `OverallScoreRank`,
`SumOfScores`, `TraitScore`.)

### Handling Geographic Regions

We'll have:

* One SDG page
* One Topic Categories page
* One Geographic Location Categories page (divided into regions, then
  countries within each region).

Note that https://macfound.opentechstrategies.com/lfc/index.php/Lists
currently points to
https://macfound.opentechstrategies.com/lfc/index.php/Special:Categories,
and the latter is a bad user experience because it's no longer just
topics -- instead, topic-categories and geo-categories are confusingly
interleaved.  We'll need to generate better pages and point to them,
hence the above plan.

Geo information comes from these fields in the proposals:

* Headquarters
* Future of Work Locations  (1-5 or so)
* Current Work Locatation   (1-5 or so)

### Action items coming out of this meeting.

* Karl to give DevOps the IP address (209.97.145.113) of the server
  that will be `torque.leverforchange.org` so they tweak DNS.
  (`macfound.opentechstrategies.com` will then become our staging
  server.)

* (Done) Karl to talk to Jason about spinning up that server.

* (Done) Karl and Frank to determine what the unplanned work has
  been, so Karl can send to Jeff to discuss with Cecilia et al, so we
  can improve this style of quick-cycle responsive iterative
  development.  Some of the things: the geo stuff, categories search,
  data presentation questions take a long time to decide and the
  decision process is very involved.  Note also, though, that some
  things get dropped, so there is some balance: for example
  voting/polling went away.

* (Done -- filed [issue #10](https://github.com/OpenTechStrategies/torque/issues/10))
  Look at having TeamComments hook into the MediaWiki page deletion
  API so that associated comments are deleted when a page is deleted.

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
