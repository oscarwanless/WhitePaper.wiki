https://qph.ec.quoracdn.net/main-qimg-5d4d2bdcafb1f42bbc1668d9d2cfebbb-c


The part of internet that is used daily is known as the surface web. It makes up approximately 4% of the internet. The rest, beyond the visible and easily accessible is in the deep web and Darknet. Deep web (coined by Mike Bergman in 2000) is unindexed content, it is sites that cannot be accessed via traditional search engine like on-demand content, banking, email, databases. Dark web, sometimes used synonymously with deep web, is accessible only with specific software, most commonly via Tor (the Onion Router) or I2P (the Invisible Internet Project). 

Darknet has many uses and despite stigma of being mostly criminal (drugs, weapons, assassins, counterfeiting, pornography, malware, information), it is also used for non-criminal purposes like political activism (especially in countries with little to no free speech and restricted internet use but also in unstable nations), privacy (businesses keeping certain topics to Darknet to avoid fraud and forged information, individuals using forums and blogs for support, for private or controversial topics), research (especially anything related to security), journalism (communication and censorship avoidance), law enforcement (sting operations, and keeping government IP addresses out of web logs) 

Accessing the Darknet is not a technical and complicated task but it should be remembered that "there is no such thing as absolute anonymity. From server handshakes to video and keystroke surveillance, someone always knows – this should be [..] number one assumption." http://fembotcollective.org/blog/2015/05/06/toolkit-anonymous/

The easiest beginner solution is Tor <https://www.torproject.org/projects/torbrowser.html.en>. It looks like a regular browser and is small enough that it can be run from a memory stick. It should be noted that NSA targets every download of TOR and then targets that IP address so the best solution is to download it using public terminal at a library or college. Anything done using Tor should be done only on Tor, no mixing accounts (e.g. using your regular email or other accounts, also no using tor email on regular browser) or any nicknames that could be traced back. Using account based systems should only be done on private networks. Information is very commonly traded commodity in both Clearnet (visible internet) and Darknet. SSD<https://ssd.eff.org/> (Surveillance Self-Defence) offers guidance for maximizing anonymity and personal security.

As the Darkweb has developed over the years we have seen many situations play out where it’s uses are both positive and negative. The Silk Road, a notorious illegal eBay of sorts on the Darkweb, was a place where literally anything you can imagine was for sale, I have seen drugs and weapons for sale with my own eyes on this site, clearly this has some serious ramifications that can cause large amounts of harm. Hence it became imperative for the police to track down Ross Ulbricht, founder of the Silk Road, in May of 2015 and arrest him to serve life in prison [1]. This application of the Darkweb is still in use today. But due to the far reaching potential that the Darkweb possess is it justified to take action against this entity as a whole, or even possible? 

Living in North Korea for instance where such websites like Facebook and Youtube have been cut off to the public is a serious infringement on a particularly important human right, the freedom of speech, the anonymity the Darkweb’s Tor browser allows for citizens of underprivileged countries is of great importance to their civil rights. This freedom exists in the Wild West of the internet though, and what else comes in the lawless west?  

After the Silk Road was disbanded in 2015 Silk Road 2.0 quickly appeared and business went back to normal, selling prostitution, discounted U.S. currency, documentation for identity theft, murder-for-hire services, and the selling of endangered animal parts. [2] All of this comes with the privilege of one's freedom of speech on the Darkweb. The illegal activity that takes place here will not stop, the anonymity given by Darkweb keeps all these dealings mostly out of reach of the law. This anonymity really is the greatest of freedom the Darkweb provides, no governments have control over the Darkweb creating a safe asylum for those who wish to speak of injustices their rulers may have invoked upon them. These are the benefits of the Darkweb and without them it seems that criminals would simply thrive amongst the anonymous, untraceable Darkweb. 

How Tor Works

Tor uses a technique known as onion routing. Onion routing is an internet protocol which is used to conceal a user’s IP address, by routing it through a series of proxy nodes, maintain by a global network of volunteers, and encrypting the traffic in transit. Each node can only know the identity of the previous node, making it so a given relay in the Tor network cannot know the complete route of the user’s data, and by extension, their identity. Each “hop” through the Tor network uses a separate key pair to make traffic further untraceable.

(diagram of Tor network here)

Exit Nodes

Exit nodes are nodes in the Tor network which serve as exit points for the user’s traffic. This node can see what data the user requested, but it cannot see the user’s identity. Exit nodes are sometimes considered to be the weak point(s) in the Tor network, and are often heavily monitored by law enforcement.

Limitations & Risks

While Tor has proven to be a highly effective means of anonymizing a user while said user’s traffic is traveling through the Tor network, Tor cannot mask a user entering and exiting the network. Most Tor users use the Tor browser bundle, or TBB. The TBB is forked from the popular Firefox browser, and therefore often carries certain exploits from Firefox. In 2016, a zero-day-exploit in Firefox was used to comprise the identities of users of the TBB on Windows, OSX, and Linux.



Tor VS I2p   

TOR routing works by wrapping packets in encryption in multiple layers and then sending the packet with its encryption key to each node to unwrap these encryption layers so that the node only knows where to send the packet and where it was received from.  

The Invisible Internet Project (I2P) routes differently than TOR. At its heart, I2P performs packet based routing as opposed to Tor’s circuit based routing. This has the benefit of permitting I2P to dynamically route around congestion and service interruptions in a manner similar to the internet’s IP routing. This provides a higher level of reliability and redundancy to the network itself. Additionally, I2P does not rely on a trusted directory service to get route information. Instead, network routes are formed and constantly updated dynamically, with each router constantly evaluating other routers and sharing what it finds. Finally, I2P establishes two independent simplex tunnels for traffic to traverse the network to and from each host as opposed to Tor’s formation of a single duplex circuit. This provides the additional benefit of only disclosing half the traffic in the case of an in-network eavesdropper.  

![i2p](https://geti2p.net/_static/images/net.png)

Benefits of TOR  

TOR has a much bigger user-base and has much more visibility in the academic and hacker communities. TOR has solved a lot of the scaling issues that I2P still has, which limits them from growing. The reason for this is that TOR is much more recognized and has way more developers than I2P. It is also funded by a lot of organizations and donors. 


Benefits of I2P  

I2P was specifically made for hidden services, unlike TOR which is more general, and is therefore much faster. It also uses garlic routing, which encrypts multiple messages at once to make it more difficult for attackers to perform traffic analysis (and law enforcement). Peers are selected through ranking and capacity, unlike TOR that takes a node for its claimed capacity. I2P uses packet switching instead of Tor’s circuit switching, which means transparent load balancing of messages across multiple peers, rather than a single path. Essentially, all peers participate in routing for others. And lastly, I2P uses its own API rather than TOR which uses SOCKS, hence making it safer to use.  


Eithical IT. “White Paper: The Dark Web.” http://www.ethicalit.net/resources/Ethical%20IT%20White%20Paper%20-%20The%20Dark%20Web.pdf

Center for Digital Ethics & Policy. “Ethical Pros and Cons of the Darknet”, Marc Davis. http://digitalethics.org/essays/ethical-pros-and-cons-of-the-darknet/

bestVPN "What is I2P? An Idiots Guide" https://www.bestvpn.com/blog/8360/i2p-idiots-introduction/

ivpn "An introduction to TOR vs I2P" https://www.ivpn.net/privacy-guides/an-introduction-to-tor-vs-i2p

geti2p "A gentle introduction to I2P" https://geti2p.net/en/docs/how/intro

geti2p "A comparison of TOR and I2P" https://geti2p.net/en/comparison/tor