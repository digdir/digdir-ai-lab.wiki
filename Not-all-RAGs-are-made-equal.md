You know the feeling. 

The seller said it was amazing, things would work perfectly out of the box. 

But now that you have packed it out and powered it up, your new gadget just doesn't live up to the hype.

That was the feeling I had after using our first implementation of a chat bot. Trained on our documentation with everything in a nice FAISS vector database and the powerful GPT-4 to magically convert similarity scored embeddings into useful, scenario specific advice. Instead, it kept saying "The information provided does not specifically relate to ..."

What is going on? Where is the magic I was promised?

Not to be deterred, and confident that I had followed the instructions on the box to the letter, I started looking for someone willing to go against the flow, bring down the hype factor a notch or two.

But before I could get around to Google'ing, this popped up on my X feed:

https://jxnl.github.io/instructor/blog/2023/09/17/rag-is-more-than-just-embedding-search/

As I read the following section, I realized what was wrong. 

> Query-Document Mismatch: This model assumes that query embedding and the content embedding are similar in the embedding space, which is not always true based on the text you're trying to search over. Only using queries that are semantically similar to the content is a huge limitation!

So it turns out that, even though Generative AI brings a lot of new things to the table, we don't get to through away ALL of our old tools.

Old fashioned text indexes still have a roll to play in this flow. 

So now we just need a usable index over our documentation, how hard can that be?
