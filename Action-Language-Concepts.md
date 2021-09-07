Whereas a class model defines abstractions, data, logic and constraints and a state model defines synchronization and context, the third facet of Executable UML is action language. It specifies the actual computation.

In Executable UML there are four kinds of activities: class method, state activity, domain operation, external entity operation. For the most part you will be concerned with the first two.

We use an open source action language, [Scrall](https://github.com/modelint/scrall.wiki),  designed to work with our execution semantics. It is entirely platform (implementation) independent and readily mapped into a script that generates efficient C code in our open source tool chain.