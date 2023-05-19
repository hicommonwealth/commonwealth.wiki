# Forum Endpoints Audit

📄 = Create
👁 = Read
✏️ = Update
❌  = Delete

Threads
- 📄`/createThread`
  - Will upsert topic, create thread, create attachments, and update author `last_active` timestamp, then creates subscription between author and thread comments/reactions.
- 👁️ `/getThreads`
  - With thread IDs passed via query params, will return specified threads with related collaborator addresses, topic and reactions.
- ✏️ `/editThread`
  -   Updates thread and adds new body to thread version history, then creates new file attachments, emits notification to subscribers for the `ThreadEdit` event, then emits the `NewMention` event to newly mentioned users.
  - Suggestions:
    - DB operations should be wrapped in a transaction.
    - There's a TODO item to update the author's `last_active` timestamp– should implement.
- ❌ `/deleteThread`
  - Deletes thread subscription and thread.
- 👁 `/bulkThreads`
  - With a cuttoff date passed via query params, will return up to 20 threads before the cutoff date– each thread includes links, collaborators, reactions and topic.
- 👁 `/activeThreads`
  - With number of threads-per-topic passed via query params, returns most recently created/commented threads (with comment counts) for all topics within the specified chain.
- 👁 `/searchDiscussions`
  - With a search term passed via query params, returns threads with matching search index data.

Comments
- 📄`/createComment`
    - With parent comment ID, thread ID and text passed via body, creates a comment and attachments, then creates subscription between author and reactions/comments.
- 👁 `/viewComments`
- ✏️ `/editComment`
- ❌ `/deleteComment`
- 👁 `/bulkComments`
- 👁 `/searchComments`

Reactions
- 📄`/createReaction`
- 👁 `/viewReactions`
- ❌ `/deleteReaction`
- 👁 `/bulkReactions`
- 👁 `/reactionsCounts`

---

General Suggestions:
- Across multiple endpoints, it is common to update the user's `last_active` column when the user performs an action. Since it's a common pattern, this can be changed into a middleware or helper utility.