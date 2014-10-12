Some plans for the functional design of Market Bucket:

# Back End #

1. Write or find a generic channel editor for cleaning up messes.
2. ~~Convert multi-channel lists to one channel with message annotations.~~
2. ~~Refactor.~~
3. **Address concurrency situation.**

# Authentication #

1. ~~Log in~~ (Wax on!)
2. ~~Log out~~ (Wax off!)
3. ~~Repair loggedIn/loggedOut hide/show for the new layout.  This includes hiding or moving down the splashy stuff unless specifically requested.~~

# UI #

Only low-priority remaining.

1. ~~Bootstrap something splashy/scrolly.~~
2. ~~Finish color repair: footer, links, hover on lists.~~
3. ~~Make it SASSy!~~
3. ~~Use background image under navbar instead of solid~~
5. ~~Solution for the fontawesome/glyphicons redundancy issue~~
3. ~~Improve the menu in responsive size. (Peter request.)~~
3. Find the missing column margins on col-xs.
3. Find the overflow on the iPhone.
4. Fix the redraw issue on the iPhone (when changing lists, zooming on other form fields). Especially **stop menu wrap on iPhone**. 
4. Solution for the offline fontawesome issue?

# List sets #

1. ~~Allow the user to share his existing set after the fact.~~
5. ~~Allow de-accessing of a list set by a non-creator member?~~
1. ~~Establish new default behavior: single list vs. triple list.~~
2. ~~Allow the user to choose a list set if he has (access to) more than one set.~~
2. **Create the default set automatically, and open automatically if it's the only set?**
2. ~~Allow (re)naming of the set.~~
3. Allow the user to set a default if he has (access to) more than one set.
4. Allow deletion/archiving of list sets (by the creator?).
6. Allow public list sets or a sandbox (currently private).
7. Allow changing the list set from private to public or back. (not possible)

# Lists #

1. ~~Display the active lists.~~
1. Create the lists in the default set automatically: now, later, archive (as channels).
2. ~~Internal renaming of now, later, archive.~~
2. ~~Allow renaming of lists.~~
3. Create the three default lists in a new (secondary) set automatically?
4. Allow more than three lists? (partial)
5. Allow archiving/deletion of (sub)lists.
6. Deletion handling: allow mass archiving/moving of list items on delete.

# Items #

1. ~~Add an item inline.~~
2. ~~Clickable tag selection when adding.~~
3. ~~Delete (archive) an item.~~
4. ~~Move an item: button for accessing existing move functions. (Peter request)~~
5. ~~Permanently delete an item.~~
6. ~~Add Peter protection layer (settings dropdown). (Peter request.)~~
7. ~~Edit an item: delete and repost.~~
6. ~~Creator-only issues with deletion!  change to a single list with sublists as annotations~~
7. Need to check more (response pagination flag) and retrieve more items if necessary.

# Tags #

0. ~~Auto-color tags~~
1. Store tag list in channel metadata.
1. Extract tag list and pre-populate tag sections.
1. Store tags in channel metadata when colored or archived (active tags are available from the channel items).
2. Allow user coloring of tags.
3. Allow copying of tags from one channel to another.  (when: upon creation? anytime?)

