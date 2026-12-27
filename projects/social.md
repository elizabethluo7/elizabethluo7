# Pennstagram · Search, recommendations and real-time chat

**NETS 2120 · University of Pennsylvania · Team project**

We built an Instagram-style web app where users could create posts, follow friends, browse a personalized feed, search content and chat in real time. I worked on the REST backend on AWS EC2, relational database design and queries, and front-end features.

## Two ways to discover content

**Personalized feed.** Our team used Spark to rank posts by propagating scores through a graph. We allocated 40% of each user’s outgoing weight to liked posts, 30% to friends and 30% to hashtags. Within each group, connections shared the weight. This kept a long list of followed hashtags from overwhelming the signal from a few liked posts. The algorithm ran periodically until convergence or 15 iterations.

**Natural language search.** We used OpenAI embeddings to index posts and a curated movie dataset in ChromaDB. LangChain connected retrieval to a language model, letting users ask questions about the indexed content. The feed predicted what a user might want to see next, while search started with a specific question.

## Keeping the interface in sync

A successful sign-up exposed a subtle integration problem. The backend could establish a session while the front end still treated the user as signed out. We traced the interaction from the session cookie through the interface state to the first authenticated page. Testing the whole sequence caught problems that individual endpoints could miss.

For chat, we stored messages in the database and used WebSockets for live delivery and notifications. That let the interface react to incoming messages without repeatedly polling for changes.

[Back to portfolio](https://github.com/elizabethluo7)
