## **User Story - Sending messages in a private chat**

As a logged-in user, I want to send a private message to another specific user so that we can communicate privately. This involves selecting the recipient, composing the message content, and initiating the send action. The sent message should only be accessible by the sender and the intended recipient, ensuring privacy.

Risk: Medium (Potential for privacy violations or communication failures if errors occur).

Priority: High (Core feature).


***


## **Acceptance Criteria:**

* User can select a valid recipient for the private message.
* User can input text content into the message field.
* Upon clicking a 'Send' action, the message is transmitted.
* Sender receives a confirmation indicating the message was sent successfully.
* The message appears in the recipient's private message inbox/view.
* The sent message content is only visible to the sender and the recipient.
* The system prevents sending messages with empty content, showing an appropriate error.
* The system prevents sending messages if no recipient is selected (either via error or disabling the send action).

Test Results: **Success**