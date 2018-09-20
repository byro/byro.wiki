Prerequisites:
* Pr1: background job runner (celery)
* Pr2: byro can receive mail (IMAP access either to the board of directors account, or a separate role account)
* Pr3: functionality to generate PDF letters
  * at least: externally provided backdrop ("letterhead"), address, message contents (instead of e-mail)
* Pr4: Implementation/interface to "e-porto"/"Internetbriefmarke"

1. Enter general meeting data
2. Select members that are to be invited
   * based on membership state (maybe membership type?), balance
   * attention: organizations vs. persons, maybe multiple contacts (plugin)
   * generate message for each member, possibly including additional data such as current account balance
     * further integration with OpenSlides even at this point already?  basically: generate a username and password for each member, include it with the invitation, link to OpenSlides instance
3. Generate e-mail for each invitee that has a valid e-mail address (also see https://github.com/byro/byro/issues/45#issuecomment-390440379 )
   * each mail has a unique message-id that is recorded in the database
   * optionally rate-limit mails to certain domains (1 mail to @googlemail.com per hour) **Pr1**
   * send mail with `NOTIFY=SUCCESS,FAILURE,DELAY` and `Disposition-Notification-To`, possibly directed to a role account (**Pr2**)
   * monitor the automatic disposition notification mailbox (**Pr1**, **Pr2**), mark progress of invitation (rejected, sent, delivered, bounced, seen) and record automatic feedback in database
   * allow to add manual disposition feedback (e.g. bounce to wrong address, failure after forward that included a successful delivery)
4. At some point, prepare list of addresses for letters:
   * every invitee that doesn't have an e-mail address
   * invitee for which mail delivery has failed
5. Generate letters (**Pr3**), same information as in e-mail<br/>OR just output recipient CSV for use with other process
   * For mass printing: Either single PDF or multiple PDFs. Caution: For single PDF duplex printing, each individual letter must be padded to an even number of pages.
   * Optional, but nice: add postage to letter PDF with Internetbriefmarke (**Pr4**)
   * Optional: Premium-services such as post office address feedback
6. Allow to enter snail mail feedback (bounced letters)

In the end there should be full visibility into which members have been invited through which channel and which invitations have been successfully received (or at least sent), with feedback on invalid or outdated data.

Optional, requires online byro: Allow members to mark whether they're attending (secret link, mostly applicable to e-mail)

In step 3, there could be an iMIP extension (RFC 6047): Include event invitation with email. This would provide attendance status, and delivery confirmation.

With iMIP support the whole mechanism can be extend for general event invitations, not just members meetings.