# Goal and scope

Bitcoin is not anonymous; transactions can easily be traced, in situations where you perhaps rather not have your money traced. 

The goal of this project is to provide an easy way for people to launch a Bitcoin anonymization service.  There are a few bitcoin anomymization services on the internet, but this is not a direct competitor to these: where these services are closed-source and ask willing people to trust them with their money for an extended period of time, Bitgloom aims to provide an open-source anonymization service that anyone accepting Bitcoins (or paying out Bitcoins) can use.

There are several reasons for this:

 * it is difficult to trust existing anonymization services with your money -- they seem to be focused primarily on the dark internet, laundering money, and ask you to trust them with your money for an extended period of time. While I am not claiming in any way that these services are malicious, people might be reluctant to trust their money with them. However, if you are already trusting a specific webshop or organisation with your Bitcoins, it would be a lot easier to trust an anonymization service ran by this same organisation. 

 * in case you are using one of the existing anonymization services, you are trusting an unknown third-party with your money; how secure is your money? I am not claiming in any way these services are malicious, so if we put aside that argument, there is still the argument of security: how good is it? We have all seen the news about Darknet markets getting hacked, and so far I have not been convinced that this could not be the case for the existing anonymization services, especially since they give absolutely no credentials at all (and some even going as far as only being available through Tor). How well are their servers secured, and what happens if their servers crash beyond recovery? Is all your money lost?

 * I believe that anyone should be able to anonymize their Bitcoins if they want to. While there might also be interest from people with bad intentions, we cannot deny that sometimes people might want to anonymously donate money to controversial destinations (think about Wikileaks, the Tor Project, human rights activists, etc). This project aims to provide an easy way for those projects (or people) to let their donors send them money anonymously. 

There are, however, some projects are too small to provide proper anonymization. To tackle this issue, pools will be able to be public or private; any pool will benefit from more people using that pool, so there is an incentive to make your pool public. From that point on, the internet should be able to take care of launching public pools itself, and as such, resolve any trust issues.

# Requirements

Here we list some (non-)obvious requirements of the project:

## Must
* the grade of anonymization greatly depends upon the size of the pool -- this should be transparent, and anonymization should be rejected if the pool is too small (in other words: the pool will enter an 'idle' state as long as not enough transactions are enqueued to provide the desired level of anonymization);
* redundancy should be provided in case of failure; we are dealing with actual financial data, so losing data (or money) is simply not an option. This could be done either via a redundant storage backend, or using a distributed consensus protocol, or maybe even storing transactions in a blockchain;
* things should be as secure as possible -- nodes should communicate in a secure protocol, the API should require oauth-like authentication, etc; minimize the attack surface on the obvious parts;
* private communication between redundant bitgloomd nodes should be secure -- there is an obvious incentive to hack our software, and we should make it impossible to MITM, preferably using public/private key authentication / SSL certificates.

## Should
* installation should be as easy as possible for 80% of the people; that means, installation via .deb or .rpm is preferred, and a zero-configuration install (configuration happens using an admin interface of bitgloomd, not via arcane config files).
* when the operator is running his install in an insecure way, we should detect it and either reject operation or have the operator very specifically acknowledge the issue (for example, if bitgloomd's private ports are publicly accessible, we should detect this and reject operation as long as this issue exists). The reason this project exists is to prevent people from reinventing the wheel and running and insecure implementation -- as such, we should make it as difficult as possible to run an insecure implementation. I like to stress out that this is different than trusting the operator: we *trust* the operator to be good, since for an operator it's always possible to fiddle with the storage backend, try to reverse-engineer the protocol and connect malicious software to it, etcetera -- protecting against those forms of insecurity is too big a task at the point of writing this. So, while we trust the operator to have good intentions, we should not trust the operator to be very smart (of course i am not talking about you).
* there are costs involved in running a bitgloom node: the (possible) transaction fees, running the servers, etc. Operators should be able to push a certain percentage of all profits into their own wallets.
* the API should be as simple as possible, RESTful, and preferably using JSON;
* client APIs should be provided for the most popular languages -- this could, however, also be a community effort. In any case, the protocol should be clearly defined.

## Could
* pools could join each other to make one big pool; this has great implications on the security and availability, so only should be considered at a (very) late stage (how do you know if another pool is trusted and doesn't use malicious software? what happens when a pool goes down?)
* public bitgloom nodes could be able to broadcast their existence to a public listing of anonymization nodes, perhaps even broadcasting data about the volume of transactions they process (and as such allows third-party to assess the level of anonymity they provide).

## Won't
* the person running the service will most likely be able to access the running wallet data; it is assumed this service is ran by a provider that already accepts or pays out the money of the person that likes to anonymize his bitcoins, so there is no big incentive in providing additional encryption on top of this. Since we need to be able to send bitcoins at-will from the wallets we manage, we need full access to these wallets (managed by bitcoind), and as such it might be impossible to completely hide the wallets from the system operator.

# Design

The bitgloom service consists of several components:

 * an api that communicates with bitcoind;
 * a component that keeps track of all accepted transactions and how they will be handled;
 * a distributed consensus service in which private communication between the bitgloomd nodes is handled;
 * a publicly exposed REST API which clients use to communicate to bitgloomd

# Implementation