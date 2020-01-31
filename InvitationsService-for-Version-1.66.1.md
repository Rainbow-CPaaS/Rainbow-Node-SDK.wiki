<p><a name="module_InvitationsService"></a></p>
<h2 id="invitationsservice">InvitationsService</h2>
<p>This services manages the invitations received/ sent from/to server.</p>
<p><strong>Access</strong>: public<br /><strong>Version</strong>: 1.66.1</p>
<ul>
<li><a href="#module_InvitationsService">InvitationsService</a>
<ul>
<li><a href="#module_InvitationsService+getAllInvitationsNumber">.getAllInvitationsNumber()</a> ⇒ <code>Array.&lt;Invitation&gt;</code></li>
<li><a href="#module_InvitationsService+getReceivedInvitations">.getReceivedInvitations()</a> ⇒ <code>Array.&lt;Invitation&gt;</code></li>
<li><a href="#module_InvitationsService+getAcceptedInvitations">.getAcceptedInvitations()</a> ⇒ <code>Array.&lt;Invitation&gt;</code></li>
<li><a href="#module_InvitationsService+getSentInvitations">.getSentInvitations()</a> ⇒ <code>Array.&lt;Invitation&gt;</code></li>
<li><a href="#module_InvitationsService+getInvitationsNumberForCounter">.getInvitationsNumberForCounter()</a> ⇒ <code>Array.&lt;Invitation&gt;</code></li>
<li><a href="#module_InvitationsService+getInvitation">.getInvitation(invitationId)</a> ⇒ <code>Invitation</code></li>
<li><a href="#module_InvitationsService+joinContactInvitation">.joinContactInvitation(contact)</a> ⇒ <code>Object</code></li>
<li><a href="#module_InvitationsService+sendInvitationByEmail">.sendInvitationByEmail(email, [customMessage])</a> ⇒ <code>Object</code></li>
<li><a href="#module_InvitationsService+cancelOneSendInvitation">.cancelOneSendInvitation(invitation)</a> ⇒ <code>Object</code></li>
<li><a href="#module_InvitationsService+reSendInvitation">.reSendInvitation(invitationId)</a> ⇒ <code>Object</code></li>
<li><a href="#module_InvitationsService+sendInvitationByEmail">.sendInvitationByEmail(listOfMails)</a> ⇒ <code>Object</code></li>
<li><a href="#module_InvitationsService+acceptInvitation">.acceptInvitation(invitation)</a> ⇒ <code>Object</code></li>
<li><a href="#module_InvitationsService+declineInvitation">.declineInvitation(invitation)</a> ⇒ <code>Object</code></li>
</ul></li>
</ul>
<p><a name="module_InvitationsService+getAllInvitationsNumber"></a></p>
<h3 id="invitationsservice.getallinvitationsnumber-array.invitation">invitationsService.getAllInvitationsNumber() ⇒ <code>Array.&lt;Invitation&gt;</code></h3>
<p>Get the number of invitations sent/received to/from others Rainbow users</p>
<p><strong>Kind</strong>: instance method of <a href="#module_InvitationsService"><code>InvitationsService</code></a><br /><strong>Returns</strong>: <code>Array.&lt;Invitation&gt;</code> - The list of invite sent<br /><strong>Access</strong>: public<br /><strong>Since</strong>: 1.65<br /><a name="module_InvitationsService+getReceivedInvitations"></a></p>
<h3 id="invitationsservice.getreceivedinvitations-array.invitation">invitationsService.getReceivedInvitations() ⇒ <code>Array.&lt;Invitation&gt;</code></h3>
<p>Get the invite received coming from Rainbow users</p>
<p><strong>Kind</strong>: instance method of <a href="#module_InvitationsService"><code>InvitationsService</code></a><br /><strong>Returns</strong>: <code>Array.&lt;Invitation&gt;</code> - The list of invitations received<br /><strong>Access</strong>: public<br /><strong>Since</strong>: 1.65<br /><a name="module_InvitationsService+getAcceptedInvitations"></a></p>
<h3 id="invitationsservice.getacceptedinvitations-array.invitation">invitationsService.getAcceptedInvitations() ⇒ <code>Array.&lt;Invitation&gt;</code></h3>
<p>Get the invites you accepted received from others Rainbow users</p>
<p><strong>Kind</strong>: instance method of <a href="#module_InvitationsService"><code>InvitationsService</code></a><br /><strong>Returns</strong>: <code>Array.&lt;Invitation&gt;</code> - The list of invite sent<br /><strong>Access</strong>: public<br /><strong>Since</strong>: 1.65<br /><a name="module_InvitationsService+getSentInvitations"></a></p>
<h3 id="invitationsservice.getsentinvitations-array.invitation">invitationsService.getSentInvitations() ⇒ <code>Array.&lt;Invitation&gt;</code></h3>
<p>Get the invites sent to others Rainbow users</p>
<p><strong>Kind</strong>: instance method of <a href="#module_InvitationsService"><code>InvitationsService</code></a><br /><strong>Returns</strong>: <code>Array.&lt;Invitation&gt;</code> - The list of invite sent<br /><strong>Access</strong>: public<br /><strong>Since</strong>: 1.65<br /><a name="module_InvitationsService+getInvitationsNumberForCounter"></a></p>
<h3 id="invitationsservice.getinvitationsnumberforcounter-array.invitation">invitationsService.getInvitationsNumberForCounter() ⇒ <code>Array.&lt;Invitation&gt;</code></h3>
<p>Get the number of invitations received from others Rainbow users</p>
<p><strong>Kind</strong>: instance method of <a href="#module_InvitationsService"><code>InvitationsService</code></a><br /><strong>Returns</strong>: <code>Array.&lt;Invitation&gt;</code> - The list of invite sent<br /><strong>Access</strong>: public<br /><strong>Since</strong>: 1.65<br /><a name="module_InvitationsService+getInvitation"></a></p>
<h3 id="invitationsservice.getinvitationinvitationid-invitation">invitationsService.getInvitation(invitationId) ⇒ <code>Invitation</code></h3>
<p>Get an invite by its id</p>
<p><strong>Kind</strong>: instance method of <a href="#module_InvitationsService"><code>InvitationsService</code></a><br /><strong>Returns</strong>: <code>Invitation</code> - The invite if found<br /><strong>Access</strong>: public<br /><strong>Since</strong>: 1.65</p>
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
<td align="left">invitationId</td>
<td align="left"><code>String</code></td>
<td align="left">the id of the invite to retrieve</td>
</tr>
</tbody>
</table>
<p><a name="module_InvitationsService+joinContactInvitation"></a></p>
<h3 id="invitationsservice.joincontactinvitationcontact-object">invitationsService.joinContactInvitation(contact) ⇒ <code>Object</code></h3>
<p>Accept a an invitation from an other Rainbow user to mutually join the network <br> Once accepted, the user will be part of your network. <br> Return a promise</p>
<p><strong>Kind</strong>: instance method of <a href="#module_InvitationsService"><code>InvitationsService</code></a><br /><strong>Returns</strong>: <code>Object</code> - A promise that contains SDK.OK if success or an object that describes the error<br /><strong>Access</strong>: public<br /><strong>Since</strong>: 1.65</p>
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
<td align="left">The invitation to accept</td>
</tr>
</tbody>
</table>
<p><a name="module_InvitationsService+sendInvitationByEmail"></a></p>
<h3 id="invitationsservice.sendinvitationbyemailemail-custommessage-object">invitationsService.sendInvitationByEmail(email, [customMessage]) ⇒ <code>Object</code></h3>
<p>Send an invitation email as UCaaS</p>
<p><strong>Kind</strong>: instance method of <a href="#module_InvitationsService"><code>InvitationsService</code></a><br /><strong>Returns</strong>: <code>Object</code> - A promise that contains the contact added or an object describing an error<br /><strong>Access</strong>: public<br /><strong>Since</strong>: 1.65</p>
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
<td align="left">email</td>
<td align="left"><code>string</code></td>
<td align="left">The email</td>
</tr>
<tr class="even">
<td align="left">[customMessage]</td>
<td align="left"><code>string</code></td>
<td align="left">The email text (optional)</td>
</tr>
</tbody>
</table>
<p><a name="module_InvitationsService+cancelOneSendInvitation"></a></p>
<h3 id="invitationsservice.cancelonesendinvitationinvitation-object">invitationsService.cancelOneSendInvitation(invitation) ⇒ <code>Object</code></h3>
<p>Cancel an invitation sent</p>
<p><strong>Kind</strong>: instance method of <a href="#module_InvitationsService"><code>InvitationsService</code></a><br /><strong>Returns</strong>: <code>Object</code> - The SDK Ok object or an error<br /><strong>Access</strong>: public<br /><strong>Since</strong>: 1.65</p>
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
<td align="left">The invitation to cancel</td>
</tr>
</tbody>
</table>
<p><a name="module_InvitationsService+reSendInvitation"></a></p>
<h3 id="invitationsservice.resendinvitationinvitationid-object">invitationsService.reSendInvitation(invitationId) ⇒ <code>Object</code></h3>
<p>Re send an invitation sent</p>
<p><strong>Kind</strong>: instance method of <a href="#module_InvitationsService"><code>InvitationsService</code></a><br /><strong>Returns</strong>: <code>Object</code> - The SDK Ok object or an error<br /><strong>Access</strong>: public<br /><strong>Since</strong>: 1.65</p>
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
<td align="left">invitationId</td>
<td align="left"><code>Number</code></td>
<td align="left">The invitation to re send</td>
</tr>
</tbody>
</table>
<p><a name="module_InvitationsService+sendInvitationByEmail"></a></p>
<h3 id="invitationsservice.sendinvitationbyemaillistofmails-object">invitationsService.sendInvitationByEmail(listOfMails) ⇒ <code>Object</code></h3>
<p>Send invitations for a list of emails as UCaaS LIMITED TO 100 invitations</p>
<p><strong>Kind</strong>: instance method of <a href="#module_InvitationsService"><code>InvitationsService</code></a><br /><strong>Returns</strong>: <code>Object</code> - A promise that the invite result or an object describing an error<br /><strong>Access</strong>: public<br /><strong>Since</strong>: 1.65</p>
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
<td align="left">listOfMails</td>
<td align="left"><code>Array</code></td>
<td align="left">The list of emails</td>
</tr>
</tbody>
</table>
<p><a name="module_InvitationsService+acceptInvitation"></a></p>
<h3 id="invitationsservice.acceptinvitationinvitation-object">invitationsService.acceptInvitation(invitation) ⇒ <code>Object</code></h3>
<p>Accept a an invitation from an other Rainbow user to mutually join the network <br> Once accepted, the user will be part of your network. <br> Return a promise</p>
<p><strong>Kind</strong>: instance method of <a href="#module_InvitationsService"><code>InvitationsService</code></a><br /><strong>Returns</strong>: <code>Object</code> - A promise that contains SDK.OK if success or an object that describes the error<br /><strong>Access</strong>: public<br /><strong>Since</strong>: 1.65</p>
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
<td align="left">The invitation to accept</td>
</tr>
</tbody>
</table>
<p><a name="module_InvitationsService+declineInvitation"></a></p>
<h3 id="invitationsservice.declineinvitationinvitation-object">invitationsService.declineInvitation(invitation) ⇒ <code>Object</code></h3>
<p>Decline an invitation from an other Rainbow user to mutually join the network <br> Once declined, the user will not be part of your network. <br> Return a promise</p>
<p><strong>Kind</strong>: instance method of <a href="#module_InvitationsService"><code>InvitationsService</code></a><br /><strong>Returns</strong>: <code>Object</code> - A promise that contains SDK.OK in case of success or an object that describes the error<br /><strong>Access</strong>: public<br /><strong>Since</strong>: 1.65</p>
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
<td align="left">The invitation to decline</td>
</tr>
</tbody>
</table>
