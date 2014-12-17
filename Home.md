# Goal and scope

Bitcoin is not anonymous; transactions can easily be traced, in situations where you perhaps rather not have your money traced. 

The goal of this project is to provide an easy way for people to launch a Bitcoin anonymization service.  There are a few bitcoin anomymization services on the internet, but this is not a direct competitor to these: where these services are closed-source and ask willing people to trust them with their money for an extended period of time, Bitgloom aims to provide an open-source anonymization service that anyone accepting Bitcoins (or paying out Bitcoins) can use.

There are several reasons for this:

 * it is difficult to trust existing anonymization services with your money -- they seem to be focused primarily on the dark internet, laundering money, and ask you to trust them with your money for an extended period of time. While I am not claiming in any way that these services are malicious, people might be reluctant to trust their money with them. However, if you are already trusting a specific webshop or organisation with your Bitcoins, it would be a lot easier to trust an anonymization service ran by this same organisation. 

 * in case you are using one of the existing anonymization services, you are trusting an unknown third-party with your money; how secure is your money? I am not claiming in any way these services are malicious, so if we put aside that argument, there is still the argument of security: how good is it? We have all seen the news about Darknet markets getting hacked, and so far I have not been convinced that this could not be the case for the existing anonymization services, especially since they give absolutely no credentials at all (and some even going as far as only being available through Tor). How well are their servers secured, and what happens if their servers crash beyond recovery? Is all your money lost?

 * I believe that anyone should be able to anonymize their Bitcoins if they want to. While there might also be interest from people with bad intentions, we cannot deny that sometimes people might want to anonymously donate money to controversial destinations (think about Wikileaks, the Tor Project, human rights activists, etc). This project aims to provide an easy way for those projects (or people) to let their donors send them money anonymously. 

There are, however, some projects are too small to provide proper anonymization. To tackle this issue, pools will be able to be public or private; any pool will benefit from more people using that pool, so there is an incentive to make your pool public. From that point on, the internet should be able to take care of launching public pools itself, and as such, resolve any trust issues.