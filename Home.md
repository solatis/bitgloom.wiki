# Goal and scope

Bitcoin is not anonymous; transactions can easily be traced, in situations where you perhaps rather not have your money traced. 

The goal of this project is to provide an easy way for people to launch a Bitcoin anonymization service.  There are a few bitcoin anomymization services on the internet, but this is not a direct competitor to these: where these services are closed-source and ask willing people to trust them with their money for an extended period of time, Bitgloom aims to provide an open-source anonymization service that anyone accepting Bitcoins (or paying out Bitcoins) can use.

There are several reasons for this:

 * it is difficult to trust existing anonymization services with your money -- they seem to be focused primarily on the dark internet, laundering money, and ask you to trust them with your money for an extended period of time. While I am not claiming in any way that these services are malicious, people might be reluctant to trust their money with them. However, if you are already trusting a specific webshop or organisation with your Bitcoins, it would be a lot easier to trust an anonymization service ran by this same organisation. 

 * in case you are using one of the existing anonymization services, you are trusting an unknown third-party with your money; how secure is your money? I am not claiming in any way these services are malicious, so if we put aside that argument, there is still the argument of security: how good is it? What type of mix are they performing? Is it a continuous mix, is it a time and/or threshold based mix? Do they use dynamic mixing modes where each payment is fractionized? 

  Furthermore, we have all seen the news about Darknet markets getting hacked, and so far I have not been convinced that this could not be the case for the existing anonymization services, especially since they give absolutely no credentials at all (and some even going as far as only being available through Tor). How well are their servers secured, and what happens if their servers crash beyond recovery? Is all your money lost?

 * I believe that anyone should be able to anonymize their Bitcoins if they want to. While there might also be interest from people with bad intentions, we cannot deny that sometimes people might want to anonymously donate money to controversial destinations (think about Wikileaks, the Tor Project, human rights activists, etc). This project aims to provide an easy way for those projects (or people) to let their donors send them money anonymously. 

There are, however, some projects are too small to provide proper anonymization. To tackle this issue, pools will be able to be public or private; any pool will benefit from more people using that pool, so there is an incentive to make your pool public. From that point on, the internet should be able to take care of launching public pools itself, and as such, resolve any trust issues.

# Requirements

Here we list some (non-)obvious requirements of the project:

## Must
* the grade of anonymization greatly depends upon the size of the pool -- this should be transparent, and anonymization should be rejected if the pool is too small (in other words: the pool will enter an 'idle' state as long as not enough transactions are enqueued to provide the desired level of anonymization);
* anonymization should be resilient against corrupted users: a user should be able to claim plausible denyability that he or she was merely forwarding money (similar like onion routing) -- we can either use a crowds protocol or a mix network (it should prevent tagging of money and so-called N-1 attacks);
* redundancy should be provided in case of failure; we are dealing with actual financial data, so losing data (or money) is simply not an option. This could be done either via a redundant storage backend, or using a distributed consensus protocol, or maybe even storing transactions in a blockchain;
* things should be as secure as possible -- nodes should communicate in a secure protocol, the API should require oauth-like authentication, etc; minimize the attack surface on the obvious parts;
* private communication between redundant bitgloomd nodes should be secure -- there is an obvious incentive to hack our software (since bitcoin wallet private keys are synchronized between nodes!), and we should make it impossible to MITM, preferably using public/private key authentication / SSL certificates.

## Should
* installation should be as easy as possible for 80% of the people; that means, installation via .deb or .rpm is preferred, and a zero-configuration install (configuration happens using an admin interface of bitgloomd, not via arcane config files).
* when the operator is running his install in an insecure way, we should detect it and either reject operation or have the operator very specifically acknowledge the issue (for example, if bitgloomd's private ports are publicly accessible, we should detect this and reject operation as long as this issue exists). The reason this project exists is to prevent people from reinventing the wheel and running and insecure implementation -- as such, we should make it as difficult as possible to run an insecure implementation. I like to stress out that this is different than trusting the operator: we *trust* the operator to be good, since for an operator it's always possible to fiddle with the storage backend, try to reverse-engineer the protocol and connect malicious software to it, etcetera -- protecting against those forms of insecurity is too big a task at the point of writing this. So, while we trust the operator to have good intentions, we should not trust the operator to be very smart (of course i am not talking about you).
* there are costs involved in running a bitgloom node: the (possible) transaction fees, running the servers, etc. Operators should be able to push a certain percentage of all profits into their own wallets.
* the API should be as simple as possible, RESTful, and preferably using JSON;
* client APIs should be provided for the most popular languages -- this could, however, also be a community effort. In any case, the protocol should be clearly defined;
* validate our mixing algorithm using a model checker (for example, PRISM model checker)

## Could
* pools could join each other to make one big pool; this has great implications on the security and availability, so only should be considered at a (very) late stage (how do you know if another pool is trusted and doesn't use malicious software? what happens when a pool goes down?) -- on the other hand, if we consider one bitgloom node as a part of a mixing proxy, using multiple nodes/proxies will greatly improve anonymization -- however, what do we do in case a message is lost? this problem might be too hard to tackle in the first release;
* public bitgloom nodes could be able to broadcast their existence to a public listing of anonymization nodes, perhaps even broadcasting data about the volume of transactions they process (and as such allows third-party to assess the level of anonymity they provide).

## Won't
* the person running the service will most likely be able to access the running wallet data; it is assumed this service is ran by a provider that already accepts or pays out the money of the person that likes to anonymize his bitcoins, so there is no big incentive in providing additional encryption on top of this. Since we need to be able to send bitcoins at-will from the wallets we manage, we need full access to these wallets (managed by bitcoind), and as such it might be impossible to completely hide the wallets from the system operator.

# Design

On a high level, the bitgloom service consists of several components:

1. an api that communicates with bitcoind;
2. a publicly exposed REST API which clients use to communicate to bitgloomd.
3. a service that anonymizes the bitcoin transactions;
4. a distributed consensus service in which private communication between the bitgloomd nodes is handled -- specifically the communications will synchronize the state of the mixing service and the pub/private keys to the bitcoin wallets;

Components #1 and #2 are pretty straightforward; #3 and #4 are more difficult to solve, which I will document here.

## Anonymization service

There are several tradeoffs we should consider when choosing an anonymization algoritm:

 * The [Dining Cryptographers](https://en.wikipedia.org/wiki/Dining_cryptographers_problem) algorithm allows very strong anonymization, but is inefficient;
 * The [Crowds](https://en.wikipedia.org/wiki/Crowds) algorithm is a more efficient, but weaker anonymization algorithm;
 * [Mix Networks](https://en.wikipedia.org/wiki/Mix_network) keeps a strong anonymization algorithm, but only the link between sender and receiver are hidden.

Mix Networks seem most appropriate for our situation: it provides very strong anonymization, is efficient, and allows easy configuration. If (big if) we ever decide to allow pools of bitgloom nodes to join each other to create one big pool, we could use each node as a mixing layer, and we only need one honest mixing layer to provide strong anonymization. 

### Mix Network

At a high level, we will consider three properties of a mix network:

1. Whether or not we will use multiple layers of mixing (commonly referred to as "proxy layers");
2. Whether or not we will use multi-payment bitcoin transactions;
3. Whether or not we use a continuous or pool mixing mode.

#### Multiple mixing proxies

Since, with a mix network, a single honest mix is enough, and we assume the operator of a bitgloomd node to be honest, a single so-called "cascading mix" is sufficient: that is, messages pass through all the mixes in fixed order, and a single honest mix is enough. Since we trust that our bitgloomd operator is honest, a single mix should be sufficient to hide the link between sender and receiver from a so-called traffic analysis attack (in our case, looking at the blockchain), as long as the pool of senders is big enough. 

However, since, in the land of Bitcoin, there would be no way to distinguish between a distributed pool or a pool with all nodes running on one server, what we will do is to *simulate* a pool of a certain size. Besides the obvious advantage that it will lay out the base framework might be ever want to go allow pools to join each other, it will make active attacks (where an attacker launches X payments of his own into the pool) much more difficult.

#### Multi-Payment transactions

In Bitcoin, you can send many payments in one big transaction, which makes it hard to determine where a receiver's Bitcoins came from. It is tempting to think that this increases anonymity, because it will be harder to determine exactly where the money came from. However, this is not true: multi-payment transactions prove that all the sending wallets belong to the same entity, thus making it a lot more vulnerable to so-called traffic analysis: an attacker only needs to send out one payment to discover many other sender/receiver wallets!

Thus, we will only send one payment in one transaction, which makes it a lot more difficult for an attacker to discover related transactions. 

#### Mixing mode

The traditional way of performing a mix is by either using a Pool-based mix: based on an implementation-defined trigger (usually a transaction or a time threshold, or a combination of those two) all transactions are mixed in a single run. The alternative way is to use a Continuous mixing mode, which I will elaborate on later.

There are two (active) attack surfaces with mix networks:

1. we have to trust all the senders;
2. (n - 1) attack, that is:
  1. the attacker blocks all senders except Bob;
  2. waits until the mix is flushed;
  3. sends (n - 1) payments of his own;
  4. recognizes his own payments, thus he infers Bob's recipient.

As long as we do not support distributed, pooled bitgloomd nodes, the (n - 1) attack will not work (since that only works if a malicious node is part of the mixers). However, several papers cite various ways to mitigate these attacks, one of the more complex ones being a Continuous (or Stop-and-Go) Mix. We base the following design on the paper "TAXONOMY OF MIXES AND DUMMY TRAFFIC" by Diaz and Preneel:

 * We use a continuous proxied mix: the mixing happens continuously, and we use several proxy layers that perform the mixing (in other words: the mixing has several steps);
 * Upon submission of a payment, the payment is split up in several chunks with a maximum chunk size;
 * Each chunk is assigned a delay before entering the entry mix pool -- this delay is chosen from a random distribution;
 * Each chunk has a path within the pool: each mixing node holds the message for a random time, in which the delay is chosen upon creation, and is also selected from a random distribution;
 * The path of the chunk is chosen at random: this ensures that both exit payments and forwarding payments occur from the same wallets, thus making it more difficult to isolate receivers;
 * The length of the chunk path should also be chosen from a random distribution, which makes our mix a so-called deterministic mix (explained later).

In contrast to pooled mixes, this design has the advantage of being extremely hard to analyze: since there is no fixed period in which a mix is performed. We cite the paper by Diaz and Preneel:

> Kesdogan et al. provide an anonymity study for the Stop-and-Go mix in [Kesdogan et al., 1998]. These calculations assume that the incoming traffic pattern can be approximated by a Poisson process. Real traffic arriving to a mix node in a network has been analyzed in [Diaz et al., 2004], and it has been found that the mix incoming traffic pattern is not Poisson and that it cannot be modeled by any known distribution, given that it is very unstable and unpredictable.

Since we are sending a payment in chunks into the mix, we are using a deterministic mix (as opposed to a binomial mix): in a deterministic mix, there is a chance denoted by P(n) that a message is sent, and thus an attacker can not really know *exactly* the amount of transactions in the mix. In our case, this is comparable to the amount of chunks we divide a payment in: by choosing the amount of chunks from a random distribution, we essentially do the same thing as flipping a coin whether a message is sent or not.

Thus, using these strategies, traffic analysis becomes really hard, and only feasible when an attacker inserts his own traffic into the pool, which leads us to the remaining problem: we have to trust all other senders. Since we always trust ourselves, the easy solution is to simply always include money of our own into the mix: we can use the money collected from other transactions for this purpose. The paper by Diaz and Preneel describe a strategy of inserting dummy traffic into the mix:

#### Dummy traffic

Our continuous mixing mode has a major advantage: we can use the strategy [proposed by Wei Dai in 1996](http://www.weidai.com/pipenet.txt), quoting the paper:

> [..] the Pipenet system, a system in which the traffic is constant: the links between mixes are padded with dummy messages whenever the real traffic is not enough to fill them. This system provides not only anonymity, but also unobservability, since an observer of the network cannot tell whether there are real messages traveling in the network or not. Unfortunately, the system is not practical due to the enormous amount of resources it needs.

Since I do not care about resources (hey, they are not mine, they are yours!), this solution at least deserves some exploration in our context: dummy traffic always has a cost, and it is important to find the right balance between anonymity and costs. 

In our context, it is important to ask: what is constant traffic? Do we want the node administrator to configure the constant traffic? What will we do when more transactions are inserted into the mix than we allow for traffic, reject those transaction? Will that not make our system vulnerable to DDoS attacks, and *increase* the risk of (n-1) attacks (as in, the attacker sending exactly as many transactions into the mix that allows only for one other transaction to be executed, thus giving the attacker a clear picture of what other transactions are occurring) ? Since we want our dummy traffic to look like real traffic, what payment amounts do we use for the dummy traffic ?

Although it makes our system slightly observable, I think using constant traffic is not a good solution, since it puts an arbitrary limit on our system that did not exist before, and thus makes our system more vulnerable for traffic analysis and denial of service attacks.

##### Dummy insertion interval

At this point, I think the best thing is to just stick with what other people have been doing: inserting dummy traffic according to one of the following three policies:

1. the mixer generates a certain amount of dummy traffic every period of time, selecting their delay from a random distribution -- this is the approach taken by [Mixmaster](https://www.whonix.org/wiki/Mixmaster);
2. always keep exactly N dummies inside, generating a new dummy whenever when a dummy is sent;
3. the mixer decides whether to generate a dummy every period of time.

I personally like the approach of the second option, since the only thing that is fixed is the amount of dummies inside the mix and is less vulnerable to timing attacks. The node operator can simply configure the amount of dummies he would like to have within his mix, which could even be dependent upon the average amount of transactions within his mix.

##### Dummy insertion location

There are two distinct places where we could insert dummies -- instead of repeating myself, I'm quoting:

> Insertion in the Pool. With this technique, the mix inserts the dummies it generates for a round in the pool. These dummies are treated as real messages by the mix after being placed in the pool.

> Insertion at the Output. If the mix is to insert the dummies at the output, then it adds the dummies to the batch of real messages taken from the pool. The mix does not modify the number of messages contained in the pool. 

> The advantages and disadvantages of these two dummy insertion options have been discussed in [Diaz and Preneel, 2004]. Here, we summarize the conclusions presented in [Diaz and Preneel, 2004]:

> * Inserting the dummies in the pool provides less anonymity and less delay that inserting them at the output;
> * When dummies are inserted at the output, binomial mixes with a random dummy policy offer more protection against the attack than deterministic mixes;
> * Inserting dummies in the pool protects deterministic mixes better than inserting them at the output when an attack is deployed.

Remembering that we are using a deterministic mix, we follow the conclusion of this paper to send dummy traffic into the pool rather than only at the output.

##### Dummy contents

Since dummies should look like real traffic, what should dummy transactions look like? Well, of course: like real traffic (dummy!) Simply take a random sample from actual transactions inserted into the pool, and use those as dummies. Depending on the amount of dummy traffic we generate, this might require the node operator to have a (seriously) big amount of "spare money" in Bitcoins, but just like a Bitcoin Exchange's trust is often based on proving that they have a certain amount of money in their pockets as a reserve, the amount of dummy traffic (and as a consequence, the amount of BTC) a node operator uses gives more trust in an anonymization service.

## Consensus protocol

Since communication between multiple bitgloomd nodes should be private, and should be resilient against MITM attacks, we should consider two additional requirements on top of a normal consensus protocol:

 * because of redundancy, multiple bitgloomd nodes in a pool can be hosted in multiple datacenters -- this opens up the possibility (or rather, increase risk of) of MITM attacks;
 * just establishing a secure connection is not enough -- an evil man in the middle could set up a proxy that fakes a certificate.

To reduce these risks, we should use SSL communications with certificate pinning: that is, preferably, all bitgloomd nodes should know each other's SSL certificate before even connecting with each other. This will require *some* configuration -- that is ok, since the only use case for this will be a distributed redundant service, in which case a lot of manual setup will be required anyway.

The consensus protocol we will use is Raft -- Haskell has one Raft implementation, but it appears to be largely unmaintained, doesn't use secure communication, etcetera. We will most likely have to roll out our own implementation.
