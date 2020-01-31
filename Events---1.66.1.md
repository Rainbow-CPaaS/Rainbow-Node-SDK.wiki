<p><a name="Events"></a></p>
<h2 id="events">Events</h2>
<p><strong>Kind</strong>: global class<br /><strong>Emits</strong>: <a href="#Events+event_rainbow_onmessageserverreceiptreceived"><code>rainbow_onmessageserverreceiptreceived</code></a>, <a href="#Events+event_rainbow_onmessagereceiptreceived"><code>rainbow_onmessagereceiptreceived</code></a>, <a href="#Events+event_rainbow_onmessagereceiptreadreceived"><code>rainbow_onmessagereceiptreadreceived</code></a>, <a href="#Events+event_rainbow_onmessagereceived"><code>rainbow_onmessagereceived</code></a>, <a href="#Events+event_rainbow_onsendmessagefailed"><code>rainbow_onsendmessagefailed</code></a>, <a href="#Events+event_rainbow_oncontactpresencechanged"><code>rainbow_oncontactpresencechanged</code></a>, <a href="#Events+event_rainbow_onpresencechanged"><code>rainbow_onpresencechanged</code></a>, <a href="#Events+event_rainbow_onconversationremoved"><code>rainbow_onconversationremoved</code></a>, <a href="#Events+event_rainbow_onconversationchanged"><code>rainbow_onconversationchanged</code></a>, <a href="#Events+event_rainbow_onallmessagedremovedfromconversationreceived"><code>rainbow_onallmessagedremovedfromconversationreceived</code></a>, <a href="#Events+event_rainbow_onchatstate"><code>rainbow_onchatstate</code></a>, <a href="#Events+event_rainbow_oncontactinformationchanged"><code>rainbow_oncontactinformationchanged</code></a>, <a href="#Events+event_rainbow_onuserinvitereceived"><code>rainbow_onuserinvitereceived</code></a>, <a href="#Events+event_rainbow_onuserinviteaccepted"><code>rainbow_onuserinviteaccepted</code></a>, <a href="#Events+event_rainbow_onuserinvitecanceled"><code>rainbow_onuserinvitecanceled</code></a>, <a href="#Events+event_rainbow_onbubbleaffiliationchanged"><code>rainbow_onbubbleaffiliationchanged</code></a>, <a href="#Events+event_rainbow_onbubbleownaffiliationchanged"><code>rainbow_onbubbleownaffiliationchanged</code></a>, <a href="#Events+event_rainbow_onbubbleinvitationreceived"><code>rainbow_onbubbleinvitationreceived</code></a>, <code>Events#event:rainbow_onbubblecustomDatachanged</code>, <a href="#Events+event_rainbow_onbubbletopicchanged"><code>rainbow_onbubbletopicchanged</code></a>, <a href="#Events+event_rainbow_onbubbleprivilegechanged"><code>rainbow_onbubbleprivilegechanged</code></a>, <a href="#Events+event_rainbow_onbubbleavatarchanged"><code>rainbow_onbubbleavatarchanged</code></a>, <a href="#Events+event_rainbow_onbubblenamechanged"><code>rainbow_onbubblenamechanged</code></a>, <a href="#Events+event_rainbow_ongroupcreated"><code>rainbow_ongroupcreated</code></a>, <a href="#Events+event_rainbow_ongroupdeleted"><code>rainbow_ongroupdeleted</code></a>, <a href="#Events+event_rainbow_ongroupupdated"><code>rainbow_ongroupupdated</code></a>, <a href="#Events+event_rainbow_onuseraddedingroup"><code>rainbow_onuseraddedingroup</code></a>, <a href="#Events+event_rainbow_onuserremovedfromgroup"><code>rainbow_onuserremovedfromgroup</code></a>, <a href="#Events+event_rainbow_onstarted"><code>rainbow_onstarted</code></a>, <a href="#Events+event_rainbow_onstopped"><code>rainbow_onstopped</code></a>, <a href="#Events+event_rainbow_onready"><code>rainbow_onready</code></a>, <a href="#Events+event_rainbow_onerror"><code>rainbow_onerror</code></a>, <a href="#Events+event_rainbow_onconnected"><code>rainbow_onconnected</code></a>, <a href="#Events+event_rainbow_onconnectionerror"><code>rainbow_onconnectionerror</code></a>, <a href="#Events+event_rainbow_ondisconnected"><code>rainbow_ondisconnected</code></a>, <a href="#Events+event_rainbow_onreconnecting"><code>rainbow_onreconnecting</code></a>, <a href="#Events+event_rainbow_onfailed"><code>rainbow_onfailed</code></a>, <a href="#Events+event_rainbow_oncallupdated"><code>rainbow_oncallupdated</code></a>, <a href="#Events+event_rainbow_onconferenced"><code>rainbow_onconferenced</code></a>, <a href="#Events+event_rainbow_ontelephonystatuschanged"><code>rainbow_ontelephonystatuschanged</code></a>, <a href="#Events+event_rainbow_onnomadicstatusevent"><code>rainbow_onnomadicstatusevent</code></a>, <a href="#Events+event_rainbow_onvoicemessageupdated"><code>rainbow_onvoicemessageupdated</code></a>, <a href="#Events+event_rainbow_oncallforwarded"><code>rainbow_oncallforwarded</code></a>, <a href="#Events+event_rainbow_onchannelmessagereceived"><code>rainbow_onchannelmessagereceived</code></a>, <a href="#Events+event_rainbow_onchannelmessagedeletedreceived"><code>rainbow_onchannelmessagedeletedreceived</code></a>, <a href="#Events+event_rainbow_onprofilefeatureupdated"><code>rainbow_onprofilefeatureupdated</code></a>, <a href="#Events+event_rainbow_onfilecreated"><code>rainbow_onfilecreated</code></a>, <a href="#Events+event_rainbow_onfileupdated"><code>rainbow_onfileupdated</code></a>, <a href="#Events+event_rainbow_onfiledeleted"><code>rainbow_onfiledeleted</code></a>, <a href="#Events+event_rainbow_onthumbnailcreated"><code>rainbow_onthumbnailcreated</code></a>, <a href="#Events+event_rainbow_onchannelupdated"><code>rainbow_onchannelupdated</code></a>, <a href="#Events+event_rainbow_onchannelusersubscription"><code>rainbow_onchannelusersubscription</code></a>, <a href="#Events+event_rainbow_onmediapropose"><code>rainbow_onmediapropose</code></a>, <a href="#Events+event_rainbow_oncalllogupdated"><code>rainbow_oncalllogupdated</code></a>, <a href="#Events+event_rainbow_oncalllogackupdated"><code>rainbow_oncalllogackupdated</code></a>, <a href="#Events+event_rainbow_onfavoritecreated"><code>rainbow_onfavoritecreated</code></a>, <a href="#Events+event_rainbow_onfavoritedeleted"><code>rainbow_onfavoritedeleted</code></a></p>
<ul>
<li><a href="#Events">Events</a>
<ul>
<li><a href="#new_Events_new">new Events()</a></li>
<li><a href="#Events+on">.on(event, callback)</a> ⇒ <code>Object</code></li>
<li><a href="#Events+once">.once(event, callback)</a> ⇒ <code>Object</code></li>
<li><a href="#Events+event_rainbow_onmessageserverreceiptreceived">&quot;rainbow_onmessageserverreceiptreceived&quot; (receipt)</a></li>
<li><a href="#Events+event_rainbow_onmessagereceiptreceived">&quot;rainbow_onmessagereceiptreceived&quot; (receipt)</a></li>
<li><a href="#Events+event_rainbow_onmessagereceiptreadreceived">&quot;rainbow_onmessagereceiptreadreceived&quot; (receipt)</a></li>
<li><a href="#Events+event_rainbow_onmessagereceived">&quot;rainbow_onmessagereceived&quot; (message)</a></li>
<li><a href="#Events+event_rainbow_onsendmessagefailed">&quot;rainbow_onsendmessagefailed&quot; (message)</a></li>
<li><a href="#Events+event_rainbow_oncontactpresencechanged">&quot;rainbow_oncontactpresencechanged&quot; (contact)</a></li>
<li><a href="#Events+event_rainbow_onpresencechanged">&quot;rainbow_onpresencechanged&quot; (presence)</a></li>
<li><a href="#Events+event_rainbow_onconversationremoved">&quot;rainbow_onconversationremoved&quot; (conversation)</a></li>
<li><a href="#Events+event_rainbow_onconversationchanged">&quot;rainbow_onconversationchanged&quot; (conversation)</a></li>
<li><a href="#Events+event_rainbow_onallmessagedremovedfromconversationreceived">&quot;rainbow_onallmessagedremovedfromconversationreceived&quot; (conversation)</a></li>
<li><a href="#Events+event_rainbow_onchatstate">&quot;rainbow_onchatstate&quot; (chatstate)</a></li>
<li><a href="#Events+event_rainbow_oncontactinformationchanged">&quot;rainbow_oncontactinformationchanged&quot; (contact)</a></li>
<li><a href="#Events+event_rainbow_onuserinvitereceived">&quot;rainbow_onuserinvitereceived&quot; (invitation)</a></li>
<li><a href="#Events+event_rainbow_onuserinviteaccepted">&quot;rainbow_onuserinviteaccepted&quot; (invitation)</a></li>
<li><a href="#Events+event_rainbow_onuserinvitecanceled">&quot;rainbow_onuserinvitecanceled&quot; (invitation)</a></li>
<li><a href="#Events+event_rainbow_onbubbleaffiliationchanged">&quot;rainbow_onbubbleaffiliationchanged&quot; (bubble)</a></li>
<li><a href="#Events+event_rainbow_onbubblepresencechanged">&quot;rainbow_onbubblepresencechanged&quot; (bubble)</a></li>
<li><a href="#Events+event_rainbow_onbubbleownaffiliationchanged">&quot;rainbow_onbubbleownaffiliationchanged&quot; (bubble)</a></li>
<li><a href="#Events+event_rainbow_onbubbledeleted">&quot;rainbow_onbubbledeleted&quot; (bubble)</a></li>
<li><a href="#Events+event_rainbow_onbubbleinvitationreceived">&quot;rainbow_onbubbleinvitationreceived&quot; (bubble)</a></li>
<li><a href="#Events+event_rainbow_onbubblecustomdatachanged">&quot;rainbow_onbubblecustomdatachanged&quot; (bubble)</a></li>
<li><a href="#Events+event_rainbow_onbubbletopicchanged">&quot;rainbow_onbubbletopicchanged&quot; (bubble)</a></li>
<li><a href="#Events+event_rainbow_onbubbleprivilegechanged">&quot;rainbow_onbubbleprivilegechanged&quot; (bubble)</a></li>
<li><a href="#Events+event_rainbow_onbubbleavatarchanged">&quot;rainbow_onbubbleavatarchanged&quot; (bubble)</a></li>
<li><a href="#Events+event_rainbow_onbubblenamechanged">&quot;rainbow_onbubblenamechanged&quot; (bubble)</a></li>
<li><a href="#Events+event_rainbow_ongroupcreated">&quot;rainbow_ongroupcreated&quot; (group)</a></li>
<li><a href="#Events+event_rainbow_ongroupdeleted">&quot;rainbow_ongroupdeleted&quot; (group)</a></li>
<li><a href="#Events+event_rainbow_ongroupupdated">&quot;rainbow_ongroupupdated&quot; (group)</a></li>
<li><a href="#Events+event_rainbow_onuseraddedingroup">&quot;rainbow_onuseraddedingroup&quot; (group, contact)</a></li>
<li><a href="#Events+event_rainbow_onuserremovedfromgroup">&quot;rainbow_onuserremovedfromgroup&quot; (group, contact)</a></li>
<li><a href="#Events+event_rainbow_onchannelmessagereceived">&quot;rainbow_onchannelmessagereceived&quot; (message)</a></li>
<li><a href="#Events+event_rainbow_onchannelmessagedeletedreceived">&quot;rainbow_onchannelmessagedeletedreceived&quot; (message)</a></li>
<li><a href="#Events+event_rainbow_onprofilefeatureupdated">&quot;rainbow_onprofilefeatureupdated&quot;</a></li>
<li><a href="#Events+event_rainbow_oncallupdated">&quot;rainbow_oncallupdated&quot;</a></li>
<li><a href="#Events+event_rainbow_onconferenced">&quot;rainbow_onconferenced&quot;</a></li>
<li><a href="#Events+event_rainbow_ontelephonystatuschanged">&quot;rainbow_ontelephonystatuschanged&quot;</a></li>
<li><a href="#Events+event_rainbow_onnomadicstatusevent">&quot;rainbow_onnomadicstatusevent&quot;</a></li>
<li><a href="#Events+event_rainbow_onvoicemessageupdated">&quot;rainbow_onvoicemessageupdated&quot;</a></li>
<li><a href="#Events+event_rainbow_oncallforwarded">&quot;rainbow_oncallforwarded&quot;</a></li>
<li><a href="#Events+event_rainbow_onfilecreated">&quot;rainbow_onfilecreated&quot;</a></li>
<li><a href="#Events+event_rainbow_onfileupdated">&quot;rainbow_onfileupdated&quot;</a></li>
<li><a href="#Events+event_rainbow_onfiledeleted">&quot;rainbow_onfiledeleted&quot;</a></li>
<li><a href="#Events+event_rainbow_onthumbnailcreated">&quot;rainbow_onthumbnailcreated&quot;</a></li>
<li><a href="#Events+event_rainbow_onchannelupdated">&quot;rainbow_onchannelupdated&quot; (id, kind)</a></li>
<li><a href="#Events+event_rainbow_onchannelusersubscription">&quot;rainbow_onchannelusersubscription&quot; (id, userId, kind)</a></li>
<li><a href="#Events+event_rainbow_onmediapropose">&quot;rainbow_onmediapropose&quot; (infos)</a></li>
<li><a href="#Events+event_rainbow_oncalllogupdated">&quot;rainbow_oncalllogupdated&quot; (calllogs)</a></li>
<li><a href="#Events+event_rainbow_oncalllogackupdated">&quot;rainbow_oncalllogackupdated&quot; (id)</a></li>
<li><a href="#Events+event_rainbow_onfavoritecreated">&quot;rainbow_onfavoritecreated&quot; (favorite)</a></li>
<li><a href="#Events+event_rainbow_onfavoritedeleted">&quot;rainbow_onfavoritedeleted&quot; (favorite)</a></li>
<li><a href="#Events+event_rainbow_onxmpperror">&quot;rainbow_onxmpperror&quot; (error)</a></li>
<li><a href="#Events+event_rainbow_onstarted">&quot;rainbow_onstarted&quot; (status)</a></li>
<li><a href="#Events+event_rainbow_onstopped">&quot;rainbow_onstopped&quot; (status)</a></li>
<li><a href="#Events+event_rainbow_onconnected">&quot;rainbow_onconnected&quot; (status)</a></li>
<li><a href="#Events+event_rainbow_onconnectionerror">&quot;rainbow_onconnectionerror&quot; (status)</a></li>
<li><a href="#Events+event_rainbow_ondisconnected">&quot;rainbow_ondisconnected&quot; (status)</a></li>
<li><a href="#Events+event_rainbow_onreconnecting">&quot;rainbow_onreconnecting&quot; (status)</a></li>
<li><a href="#Events+event_rainbow_onfailed">&quot;rainbow_onfailed&quot; (status)</a></li>
<li><a href="#Events+event_rainbow_onready">&quot;rainbow_onready&quot; (status)</a></li>
<li><a href="#Events+event_rainbow_onerror">&quot;rainbow_onerror&quot; (error)</a></li>
</ul></li>
</ul>
<p><a name="new_Events_new"></a></p>
<h3 id="new-events">new Events()</h3>
<p>This module fires every events that come from Rainbow.<br/> To receive them, you need to subscribe individually to each of the following events<br/></p>
<p><a name="Events+on"></a></p>
<h3 id="events.onevent-callback-object">events.on(event, callback) ⇒ <code>Object</code></h3>
<p>Subscribe to an event</p>
<p><strong>Kind</strong>: instance method of <a href="#Events"><code>Events</code></a><br /><strong>Returns</strong>: <code>Object</code> - The events instance to be able to chain subscriptions<br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">event</td>
<td align="left"><code>string</code></td>
<td align="left">The event name to subscribe</td>
</tr>
<tr class="even">
<td align="left">callback</td>
<td align="left"><code>function</code></td>
<td align="left">The function called when the even is fired</td>
</tr>
</tbody>
</table>
<p><a name="Events+once"></a></p>
<h3 id="events.onceevent-callback-object">events.once(event, callback) ⇒ <code>Object</code></h3>
<p>Subscribe to an event only one time (fired only the first time)</p>
<p><strong>Kind</strong>: instance method of <a href="#Events"><code>Events</code></a><br /><strong>Returns</strong>: <code>Object</code> - The events instance to be able to chain subscriptions<br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">event</td>
<td align="left"><code>string</code></td>
<td align="left">The event name to subscribe</td>
</tr>
<tr class="even">
<td align="left">callback</td>
<td align="left"><code>function</code></td>
<td align="left">The function called when the even is fired</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onmessageserverreceiptreceived"></a></p>
<h3 id="rainbow_onmessageserverreceiptreceived-receipt">&quot;rainbow_onmessageserverreceiptreceived&quot; (receipt)</h3>
<p>Fired when the message has been received by the server</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">receipt</td>
<td align="left"><code>Object</code></td>
<td align="left">The receipt received by the server</td>
</tr>
<tr class="even">
<td align="left">receipt.event</td>
<td align="left"><code>string</code></td>
<td align="left">The type of receipt. Can be <code>read</code> or <code>received</code>. Should be <code>received</code> in that case</td>
</tr>
<tr class="odd">
<td align="left">receipt.entity</td>
<td align="left"><code>string</code></td>
<td align="left">The entity who sent the receipt. Can be <code>server</code> or <code>client</code>. Should be <code>server</code> in that case</td>
</tr>
<tr class="even">
<td align="left">receipt.type</td>
<td align="left"><code>string</code></td>
<td align="left">The type of the message. Can be <code>chat</code> or <code>groupchat</code>.</td>
</tr>
<tr class="odd">
<td align="left">receipt.id</td>
<td align="left"><code>string</code></td>
<td align="left">The id of the message sent (linked to that receipt)</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onmessagereceiptreceived"></a></p>
<h3 id="rainbow_onmessagereceiptreceived-receipt">&quot;rainbow_onmessagereceiptreceived&quot; (receipt)</h3>
<p>Fired when the message has been received by the recipient</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">receipt</td>
<td align="left"><code>Object</code></td>
<td align="left">The receipt received by the server</td>
</tr>
<tr class="even">
<td align="left">receipt.event</td>
<td align="left"><code>string</code></td>
<td align="left">The type of receipt. Can be <code>read</code> or <code>received</code>. Should be <code>received</code> in that case</td>
</tr>
<tr class="odd">
<td align="left">receipt.entity</td>
<td align="left"><code>string</code></td>
<td align="left">The entity who sent the receipt. Can be <code>server</code> or <code>client</code>. Should be <code>client</code> in that case</td>
</tr>
<tr class="even">
<td align="left">receipt.type</td>
<td align="left"><code>string</code></td>
<td align="left">The type of the message. Can be <code>chat</code> or <code>groupchat</code></td>
</tr>
<tr class="odd">
<td align="left">receipt.id</td>
<td align="left"><code>string</code></td>
<td align="left">The id of the message sent (linked to that receipt)</td>
</tr>
<tr class="even">
<td align="left">receipt.fromJid</td>
<td align="left"><code>string</code></td>
<td align="left">The Bare JID of the recipient who sent this receipt,</td>
</tr>
<tr class="odd">
<td align="left">receipt.resource</td>
<td align="left"><code>string</code></td>
<td align="left">The resource JID of the recipient who sent this receipt</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onmessagereceiptreadreceived"></a></p>
<h3 id="rainbow_onmessagereceiptreadreceived-receipt">&quot;rainbow_onmessagereceiptreadreceived&quot; (receipt)</h3>
<p>Fired when the message has been read by the recipient</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">receipt</td>
<td align="left"><code>Object</code></td>
<td align="left">The receipt received by the server</td>
</tr>
<tr class="even">
<td align="left">receipt.event</td>
<td align="left"><code>string</code></td>
<td align="left">The type of receipt. Can be <code>read</code> or <code>received</code>. Should be <code>read</code> in that case</td>
</tr>
<tr class="odd">
<td align="left">receipt.entity</td>
<td align="left"><code>string</code></td>
<td align="left">The entity who sent the receipt. Can be <code>server</code> or <code>client</code>. Should be <code>client</code> in that case</td>
</tr>
<tr class="even">
<td align="left">receipt.type</td>
<td align="left"><code>string</code></td>
<td align="left">The type of the message. Can be <code>chat</code> or <code>groupchat</code></td>
</tr>
<tr class="odd">
<td align="left">receipt.id</td>
<td align="left"><code>string</code></td>
<td align="left">The id of the message sent (linked to that receipt)</td>
</tr>
<tr class="even">
<td align="left">receipt.fromJid</td>
<td align="left"><code>string</code></td>
<td align="left">The Bare JID of the recipient who sent this receipt,</td>
</tr>
<tr class="odd">
<td align="left">receipt.resource</td>
<td align="left"><code>string</code></td>
<td align="left">The resource JID of the recipient who sent this receipt</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onmessagereceived"></a></p>
<h3 id="rainbow_onmessagereceived-message">&quot;rainbow_onmessagereceived&quot; (message)</h3>
<p>Fired when a chat message is received (in a one-to-one conversation or in a Bubble conversation)</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">message</td>
<td align="left"><code>Message</code></td>
<td align="left">The message received</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onsendmessagefailed"></a></p>
<h3 id="rainbow_onsendmessagefailed-message">&quot;rainbow_onsendmessagefailed&quot; (message)</h3>
<p>Fired when a chat message with no-store attribut sent has failed.</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">message</td>
<td align="left"><code>Message</code></td>
<td align="left">The message which failed to be sent.</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_oncontactpresencechanged"></a></p>
<h3 id="rainbow_oncontactpresencechanged-contact">&quot;rainbow_oncontactpresencechanged&quot; (contact)</h3>
<p>Fired when the presence of a contact changes</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">contact</td>
<td align="left"><code>Contact</code></td>
<td align="left">The contact</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onpresencechanged"></a></p>
<h3 id="rainbow_onpresencechanged-presence">&quot;rainbow_onpresencechanged&quot; (presence)</h3>
<p>This event is fired when the presence of the connected user changes <br/> status may be <br/> + &quot;unknow&quot;,<br/> + &quot;online&quot; (with message &quot;&quot; | &quot;mode=auto&quot;),<br/> + &quot;away&quot; (with message &quot;&quot; ),<br/> + &quot;xa&quot; (with message &quot;&quot;| &quot;away&quot;),<br/> + &quot;dnd&quot; (with message &quot;&quot; | &quot;audio&quot; | &quot;video&quot; | &quot;sharing&quot; | &quot;presentation&quot;)<br/> This event is also a confirmation from the server that the new presence value has been set</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">presence</td>
<td align="left"><code>Object</code></td>
<td align="left">The presence object updated (jid, status, message, stamp)</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onconversationremoved"></a></p>
<h3 id="rainbow_onconversationremoved-conversation">&quot;rainbow_onconversationremoved&quot; (conversation)</h3>
<p>This event is fired when a conversation has been removed</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">conversation</td>
<td align="left"><code>Object</code></td>
<td align="left">The conversation object</td>
</tr>
<tr class="even">
<td align="left">conversation.conversationId</td>
<td align="left"><code>String</code></td>
<td align="left">Conversation identifier</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onconversationchanged"></a></p>
<h3 id="rainbow_onconversationchanged-conversation">&quot;rainbow_onconversationchanged&quot; (conversation)</h3>
<p>This event is fired when a conversation has changed</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">conversation</td>
<td align="left"><code>Conversation</code></td>
<td align="left">The conversation</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onallmessagedremovedfromconversationreceived"></a></p>
<h3 id="rainbow_onallmessagedremovedfromconversationreceived-conversation">&quot;rainbow_onallmessagedremovedfromconversationreceived&quot; (conversation)</h3>
<p>This event is fired when a conversation has changed</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">conversation</td>
<td align="left"><code>Conversation</code></td>
<td align="left">The conversation where the messages as all been removed.</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onchatstate"></a></p>
<h3 id="rainbow_onchatstate-chatstate">&quot;rainbow_onchatstate&quot; (chatstate)</h3>
<p>This event is fired when a chatstate event occurs</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">chatstate</td>
<td align="left"><code>Object</code></td>
<td align="left">The chatstate</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_oncontactinformationchanged"></a></p>
<h3 id="rainbow_oncontactinformationchanged-contact">&quot;rainbow_oncontactinformationchanged&quot; (contact)</h3>
<p>This event is fired when a conversation has been removed</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">contact</td>
<td align="left"><code>Contact</code></td>
<td align="left">The contact</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onuserinvitereceived"></a></p>
<h3 id="rainbow_onuserinvitereceived-invitation">&quot;rainbow_onuserinvitereceived&quot; (invitation)</h3>
<p>Fired when an user invitation is received</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">invitation</td>
<td align="left"><code>Invitation</code></td>
<td align="left">The invitation received</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onuserinviteaccepted"></a></p>
<h3 id="rainbow_onuserinviteaccepted-invitation">&quot;rainbow_onuserinviteaccepted&quot; (invitation)</h3>
<p>Fired when an user invitation is accepted</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">invitation</td>
<td align="left"><code>Invitation</code></td>
<td align="left">The invitation accepted</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onuserinvitecanceled"></a></p>
<h3 id="rainbow_onuserinvitecanceled-invitation">&quot;rainbow_onuserinvitecanceled&quot; (invitation)</h3>
<p>Fired when an user invitation is canceled</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">invitation</td>
<td align="left"><code>Invitation</code></td>
<td align="left">The invitation canceled</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onbubbleaffiliationchanged"></a></p>
<h3 id="rainbow_onbubbleaffiliationchanged-bubble">&quot;rainbow_onbubbleaffiliationchanged&quot; (bubble)</h3>
<p>Fired when a user changes his affiliation with a bubble</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">bubble</td>
<td align="left"><code>Bubble</code></td>
<td align="left">The bubble updated</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onbubblepresencechanged"></a></p>
<h3 id="rainbow_onbubblepresencechanged-bubble">&quot;rainbow_onbubblepresencechanged&quot; (bubble)</h3>
<p>Fired when a presence changes is a user connected bubble</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">bubble</td>
<td align="left"><code>Bubble</code></td>
<td align="left">The bubble updated</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onbubbleownaffiliationchanged"></a></p>
<h3 id="rainbow_onbubbleownaffiliationchanged-bubble">&quot;rainbow_onbubbleownaffiliationchanged&quot; (bubble)</h3>
<p>Fired when a user changes the user connected affiliation with a bubble</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">bubble</td>
<td align="left"><code>Bubble</code></td>
<td align="left">The bubble updated</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onbubbledeleted"></a></p>
<h3 id="rainbow_onbubbledeleted-bubble">&quot;rainbow_onbubbledeleted&quot; (bubble)</h3>
<p>Fired when a user deletes a bubble the user is affiliated to</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">bubble</td>
<td align="left"><code>Bubble</code></td>
<td align="left">The bubble deleted</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onbubbleinvitationreceived"></a></p>
<h3 id="rainbow_onbubbleinvitationreceived-bubble">&quot;rainbow_onbubbleinvitationreceived&quot; (bubble)</h3>
<p>Fired when an invitation to join a bubble is received</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">bubble</td>
<td align="left"><code>Bubble</code></td>
<td align="left">The invitation bubble</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onbubblecustomdatachanged"></a></p>
<h3 id="rainbow_onbubblecustomdatachanged-bubble">&quot;rainbow_onbubblecustomdatachanged&quot; (bubble)</h3>
<p>Fired when the custom data of a bubble has changed</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">bubble</td>
<td align="left"><code>Bubble</code></td>
<td align="left">The bubble updated with the new custom data set</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onbubbletopicchanged"></a></p>
<h3 id="rainbow_onbubbletopicchanged-bubble">&quot;rainbow_onbubbletopicchanged&quot; (bubble)</h3>
<p>Fired when the topic of a bubble has changed</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">bubble</td>
<td align="left"><code>Bubble</code></td>
<td align="left">The bubble updated with the new topic set</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onbubbleprivilegechanged"></a></p>
<h3 id="rainbow_onbubbleprivilegechanged-bubble">&quot;rainbow_onbubbleprivilegechanged&quot; (bubble)</h3>
<p>Fired when the privilage of a bubble has changed</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">bubble</td>
<td align="left"><code>Object</code></td>
<td align="left">The bubble updated with the new privilege set privilege The privilege updated (Can be moderator, user, owner)</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onbubbleavatarchanged"></a></p>
<h3 id="rainbow_onbubbleavatarchanged-bubble">&quot;rainbow_onbubbleavatarchanged&quot; (bubble)</h3>
<p>Fired when the avatar of a bubble has changed</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">bubble</td>
<td align="left"><code>Bubble</code></td>
<td align="left">The bubble updated with a new avatar</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onbubblenamechanged"></a></p>
<h3 id="rainbow_onbubblenamechanged-bubble">&quot;rainbow_onbubblenamechanged&quot; (bubble)</h3>
<p>Fired when the name of a bubble has changed</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">bubble</td>
<td align="left"><code>Bubble</code></td>
<td align="left">The bubble updated with the new name set</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_ongroupcreated"></a></p>
<h3 id="rainbow_ongroupcreated-group">&quot;rainbow_ongroupcreated&quot; (group)</h3>
<p>Fired when a group is created</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">group</td>
<td align="left"><code>Group</code></td>
<td align="left">The created group</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_ongroupdeleted"></a></p>
<h3 id="rainbow_ongroupdeleted-group">&quot;rainbow_ongroupdeleted&quot; (group)</h3>
<p>Fired when a group is deleted</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">group</td>
<td align="left"><code>Group</code></td>
<td align="left">The deleted group</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_ongroupupdated"></a></p>
<h3 id="rainbow_ongroupupdated-group">&quot;rainbow_ongroupupdated&quot; (group)</h3>
<p>Fired when a group is updated</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">group</td>
<td align="left"><code>Group</code></td>
<td align="left">The updated group</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onuseraddedingroup"></a></p>
<h3 id="rainbow_onuseraddedingroup-group-contact">&quot;rainbow_onuseraddedingroup&quot; (group, contact)</h3>
<p>Fired when a user is added in a group</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">group</td>
<td align="left"><code>Group</code></td>
<td align="left">The group where the user is added</td>
</tr>
<tr class="even">
<td align="left">contact</td>
<td align="left"><code>Contact</code></td>
<td align="left">The user added</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onuserremovedfromgroup"></a></p>
<h3 id="rainbow_onuserremovedfromgroup-group-contact">&quot;rainbow_onuserremovedfromgroup&quot; (group, contact)</h3>
<p>Fired when a user is removed from a group</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">group</td>
<td align="left"><code>Group</code></td>
<td align="left">The group where the user is removed</td>
</tr>
<tr class="even">
<td align="left">contact</td>
<td align="left"><code>Contact</code></td>
<td align="left">The user removed</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onchannelmessagereceived"></a></p>
<h3 id="rainbow_onchannelmessagereceived-message">&quot;rainbow_onchannelmessagereceived&quot; (message)</h3>
<p>Fired when a message is received from a channel</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">message</td>
<td align="left"><code>ChannelMessage</code></td>
<td align="left">The message received</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onchannelmessagedeletedreceived"></a></p>
<h3 id="rainbow_onchannelmessagedeletedreceived-message">&quot;rainbow_onchannelmessagedeletedreceived&quot; (message)</h3>
<p>Fired when a message is received from a channel</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">message</td>
<td align="left"><code>messageId</code></td>
<td align="left">The id of the deleted message received</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onprofilefeatureupdated"></a></p>
<h3 id="rainbow_onprofilefeatureupdated">&quot;rainbow_onprofilefeatureupdated&quot;</h3>
<p>Fired when a profile feature updated event is received</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<p> |</p>
<p><a name="Events+event_rainbow_oncallupdated"></a></p>
<h3 id="rainbow_oncallupdated">&quot;rainbow_oncallupdated&quot;</h3>
<p>Fired when a call event is received</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<p>Type |<br />--- |<br /><code>data</code> |</p>
<p><a name="Events+event_rainbow_onconferenced"></a></p>
<h3 id="rainbow_onconferenced">&quot;rainbow_onconferenced&quot;</h3>
<p>Fired when a conference event is received</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<p>Type |<br />--- |<br /><code>data</code> |</p>
<p><a name="Events+event_rainbow_ontelephonystatuschanged"></a></p>
<h3 id="rainbow_ontelephonystatuschanged">&quot;rainbow_ontelephonystatuschanged&quot;</h3>
<p>Fired when status of the telephony service event is received</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<p>Type |<br />--- |<br /><code>data</code> |</p>
<p><a name="Events+event_rainbow_onnomadicstatusevent"></a></p>
<h3 id="rainbow_onnomadicstatusevent">&quot;rainbow_onnomadicstatusevent&quot;</h3>
<p>Fired for nomadic of the telephony event</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<p>Type |<br />--- |<br /><code>data</code> |</p>
<p><a name="Events+event_rainbow_onvoicemessageupdated"></a></p>
<h3 id="rainbow_onvoicemessageupdated">&quot;rainbow_onvoicemessageupdated&quot;</h3>
<p>Fired when a voice message updated event is received</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<p>Type |<br />--- |<br /><code>data</code> |</p>
<p><a name="Events+event_rainbow_oncallforwarded"></a></p>
<h3 id="rainbow_oncallforwarded">&quot;rainbow_oncallforwarded&quot;</h3>
<p>Fired when a call forwarded event is received</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<p>Type |<br />--- |<br /><code>data</code> |</p>
<p><a name="Events+event_rainbow_onfilecreated"></a></p>
<h3 id="rainbow_onfilecreated">&quot;rainbow_onfilecreated&quot;</h3>
<p>Fired when a file created event is received</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<p>Type |<br />--- |<br /><code>data</code> |</p>
<p><a name="Events+event_rainbow_onfileupdated"></a></p>
<h3 id="rainbow_onfileupdated">&quot;rainbow_onfileupdated&quot;</h3>
<p>Fired when a file updated event is received</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<p>Type |<br />--- |<br /><code>data</code> |</p>
<p><a name="Events+event_rainbow_onfiledeleted"></a></p>
<h3 id="rainbow_onfiledeleted">&quot;rainbow_onfiledeleted&quot;</h3>
<p>Fired when a file deleted event is received</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<p>Type |<br />--- |<br /><code>data</code> |</p>
<p><a name="Events+event_rainbow_onthumbnailcreated"></a></p>
<h3 id="rainbow_onthumbnailcreated">&quot;rainbow_onthumbnailcreated&quot;</h3>
<p>Fired when a thumbnail created event is received</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<p>Type |<br />--- |<br /><code>data</code> |</p>
<p><a name="Events+event_rainbow_onchannelupdated"></a></p>
<h3 id="rainbow_onchannelupdated-id-kind">&quot;rainbow_onchannelupdated&quot; (id, kind)</h3>
<p>Fired when a channel update event is received</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">id</td>
<td align="left"><code>String</code></td>
<td align="left">The id of the channel</td>
</tr>
<tr class="even">
<td align="left">kind</td>
<td align="left"><code>Number</code></td>
<td align="left">The kind of change (ADD: 0, UPDATE: 1, REMOVE: 2, SUBSCRIBE: 4, UNSUBSCRIBE: 5)</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onchannelusersubscription"></a></p>
<h3 id="rainbow_onchannelusersubscription-id-userid-kind">&quot;rainbow_onchannelusersubscription&quot; (id, userId, kind)</h3>
<p>Fired when a user channel subscription event is received</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">id</td>
<td align="left"><code>String</code></td>
<td align="left">The id of the channel</td>
</tr>
<tr class="even">
<td align="left">userId</td>
<td align="left"><code>String</code></td>
<td align="left">The id of the user</td>
</tr>
<tr class="odd">
<td align="left">kind</td>
<td align="left"><code>Number</code></td>
<td align="left">The kind of change (SUBSCRIBE: 4, UNSUBSCRIBE: 5)</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onmediapropose"></a></p>
<h3 id="rainbow_onmediapropose-infos">&quot;rainbow_onmediapropose&quot; (infos)</h3>
<p>Fired when received an event of propose for media.</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">infos</td>
<td align="left"><code>Object</code></td>
<td align="left">about the proposed for media : { Contact } infos about the contact who proposed for media { media } infos about media for the proposed event.</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_oncalllogupdated"></a></p>
<h3 id="rainbow_oncalllogupdated-calllogs">&quot;rainbow_oncalllogupdated&quot; (calllogs)</h3>
<p>Fired when the calllog is updated</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">calllogs</td>
<td align="left"><code>Object</code></td>
<td align="left">The callogs of the user</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_oncalllogackupdated"></a></p>
<h3 id="rainbow_oncalllogackupdated-id">&quot;rainbow_oncalllogackupdated&quot; (id)</h3>
<p>Fired when the number of ack of calllog changes</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">id</td>
<td align="left"><code>Object</code></td>
<td align="left">The calllog of the user</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onfavoritecreated"></a></p>
<h3 id="rainbow_onfavoritecreated-favorite">&quot;rainbow_onfavoritecreated&quot; (favorite)</h3>
<p>Fired when a favorite is added to the loggued in user.</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">favorite</td>
<td align="left"><code>Favorite</code></td>
<td align="left">The favorite created</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onfavoritedeleted"></a></p>
<h3 id="rainbow_onfavoritedeleted-favorite">&quot;rainbow_onfavoritedeleted&quot; (favorite)</h3>
<p>Fired when a favorite is suppressed to the loggued in user.</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">favorite</td>
<td align="left"><code>Favorite</code></td>
<td align="left">The favorite deleted</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onxmpperror"></a></p>
<h3 id="rainbow_onxmpperror-error">&quot;rainbow_onxmpperror&quot; (error)</h3>
<p>Fired when an XMPP Error events happens.</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">error</td>
<td align="left"><code>Object</code></td>
<td align="left">xmpp received.</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onstarted"></a></p>
<h3 id="rainbow_onstarted-status">&quot;rainbow_onstarted&quot; (status)</h3>
<p>Fired when the SDK has successfully started (not yet signed in)</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">status</td>
<td align="left"><code>Object</code></td>
<td align="left">The event status</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onstopped"></a></p>
<h3 id="rainbow_onstopped-status">&quot;rainbow_onstopped&quot; (status)</h3>
<p>Fired when the SDK has been successfully stopped (all services have been stopped)</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">status</td>
<td align="left"><code>Object</code></td>
<td align="left">The event status</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onconnected"></a></p>
<h3 id="rainbow_onconnected-status">&quot;rainbow_onconnected&quot; (status)</h3>
<p>Fired when the connection is successfull with Rainbow (signin complete)</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">status</td>
<td align="left"><code>Object</code></td>
<td align="left">The event status</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onconnectionerror"></a></p>
<h3 id="rainbow_onconnectionerror-status">&quot;rainbow_onconnectionerror&quot; (status)</h3>
<p>Fired when the connection can't be done with Rainbow (ie. issue on sign-in)</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">status</td>
<td align="left"><code>Object</code></td>
<td align="left">The event status</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_ondisconnected"></a></p>
<h3 id="rainbow_ondisconnected-status">&quot;rainbow_ondisconnected&quot; (status)</h3>
<p>Fired when the SDK lost the connection with Rainbow</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">status</td>
<td align="left"><code>Object</code></td>
<td align="left">The event status</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onreconnecting"></a></p>
<h3 id="rainbow_onreconnecting-status">&quot;rainbow_onreconnecting&quot; (status)</h3>
<p>Fired when the SDK tries to reconnect</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">status</td>
<td align="left"><code>Object</code></td>
<td align="left">The event status</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onfailed"></a></p>
<h3 id="rainbow_onfailed-status">&quot;rainbow_onfailed&quot; (status)</h3>
<p>Fired when the SDK didn't succeed to reconnect and stop trying</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">status</td>
<td align="left"><code>Object</code></td>
<td align="left">The event status</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onready"></a></p>
<h3 id="rainbow_onready-status">&quot;rainbow_onready&quot; (status)</h3>
<p>Fired when the SDK is connected to Rainbow and ready to be used</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">status</td>
<td align="left"><code>Object</code></td>
<td align="left">The event status</td>
</tr>
</tbody>
</table>
<p><a name="Events+event_rainbow_onerror"></a></p>
<h3 id="rainbow_onerror-error">&quot;rainbow_onerror&quot; (error)</h3>
<p>Fired when something goes wrong (ie: bad 'configurations' parameter...). Used by application to stop, start the sdk again.</p>
<p><strong>Kind</strong>: event emitted by <a href="#Events"><code>Events</code></a><br /><strong>Access</strong>: public</p>
<table>
<thead>
<tr class="header">
<th align="left">Param</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">error</td>
<td align="left"><code>Object</code></td>
<td align="left">The error received</td>
</tr>
</tbody>
</table>
