Target Audience:
* Software Architects
* Software Developers/Engineers
* Product Owners

If your looking to save money and save face due to potential embarrassment because your business assets have been compromised, continue reading. If your looking to become better at delivering secure solutions, continue reading.

Traditionally security has often been applied at the end of projects where it's most costly in the development life cycle to re-design and re-deploy. This is why security, in fact quality in general, is often seen as being to expensive and corners are cut.

Moving much of the focus of labour intensive and costly security assessments and tests being performed by deeply specialised security consultants to automated approaches that can be crafted by the Development Team within each Sprint.

The processes and practices I'm going to introduce will help you reduce (the most likely to be compromised (thus removing wasted effort)) security defects at the earliest possible point in time. Right where they are introduced. Iterate on Design -> Build -> Break, at every point of the development life cycle. Including within each Sprint for each Product Backlog Item (PBI) that's pulled into work in progress (WIP). We become good at what we do by failing fast in development, fixing it, then trying again. This same strategy applies to all areas of life.  
> Don't wait until you're on the stage, where the cost of your mistakes are at their highest.

<br>

The crux of the Bruce Schneier Sensible Security Model (SSM) can be found [here](http://www.win.tue.nl/~wstomv/quotes/beyond-fear.html).

"MS" identifies a Microsoft resource.
"OWASP" identifies an "Open Web Application Security Project" resource.

Iterate on the 30,000' view, then iterate on each of the 10,000' views that are applicable for your specific domain and system.

_At this stage a lot of the content is in an external presentation to be delivered at [CampJS](http://v.campjs.com/#kim-carter)_

## Starting with the 30,000' view

![30,000' view](BinaryMist-Approach-To-Threat-Modeling-Assets/30000View.gif)

This modeling process should be performed by a collection of the following people:
 1. Deeply technical (software expert (developer/engineer)). I specifically don't mention tester(s) here, as testing is the job of the developer. The developer is responsible for delivering high quality working code every Sprint.
 2. Network expert(s)
 3. Domain expert(s) 
 4. The person solely responsible for the project or product being delivered
 5. Person(s) with security specialisations in the areas involved in the finished product. Remember you need to step back in order for your peripheral vision to kick in.

Having this process performed by a team brings out the best in everyone. There are of course times when it's more effective to break out and work alone for a period of time.

### 1. SSM Asset Identification
* [MS 1. Identify Assets](https://msdn.microsoft.com/en-us/library/ff648644.aspx#c03618429_006)
* [OWASP Asseets](https://www.owasp.org/index.php/Application_Threat_Modeling#Assets)

Assets will often emerge as you progress through the following steps.

### 2. SSM Identify Risks
* [MS 2. Create an Architecture Overview](https://msdn.microsoft.com/en-us/library/ff648644.aspx#c03618429_007)
* [MS 3. Decompose the Application](https://msdn.microsoft.com/en-us/library/ff648644.aspx#c03618429_008)
* [MS 4. Identify the Threats](https://msdn.microsoft.com/en-us/library/ff648644.aspx#c03618429_009)
* [OWASP Threat Model Information](https://www.owasp.org/index.php/Application_Threat_Modeling#Threat_Model_Information)
* [OWASP External Dependencies](https://www.owasp.org/index.php/Application_Threat_Modeling#External_Dependencies)
* [OWASP Entry Points](https://www.owasp.org/index.php/Application_Threat_Modeling#Entry_Points)

 I also like to abstract things a bit here and think about some of the entities that could be risky to the target business.

<a name="threat-agents"/>
 ![threat agents opponents](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatAgents.gif)

 Then think about some of the relationships the target business depends on...  
How they could be leaking IP.

<a name="likelihood-and-impact"/>
 ![how might your threat agents gain access](BinaryMist-Approach-To-Threat-Modeling-Assets/LikelihoodAndImpact.gif)

<a name="ms-5-document-the-threats"/>
* [MS 5. Document the Threats](https://msdn.microsoft.com/en-us/library/ff648644.aspx#c03618429_010)
<a name="owasp-risk-rating-methodology"/>
* [OWASP Risk Rating Methodology](https://www.owasp.org/index.php/OWASP_Risk_Rating_Methodology) Used in my talk ["Does Your Cloud Solution Look Like a Mushroom"](https://speakerdeck.com/binarymist/does-your-cloud-solution-look-like-a-mushroom) on slides
 * Likelihood "Threat Agent Factors"
 * Likelihood "Vulnerability Factors"
 * Impact    "Technical Factors"
 * Impact    "Business Factors"  

<a name="intel-threat-agent-library"/>
  and the [Intel Threat Agent Library](http://www.sbs.ox.ac.uk/cybersecurity-capacity/system/files/Intel%20-%20Threat%20Agent%20Library%20Helps%20Identify%20Information%20Security%20Risks.pdf)
* [OWASP Threat Analysis](https://www.owasp.org/index.php/Application_Threat_Modeling#Threat_Analysis)
<a name="owasp-ranking-of-threats"/>
* [OWASP Ranking of Threats](https://www.owasp.org/index.php/Application_Threat_Modeling#Ranking_of_Threats)
<a name="ms-6-rate-the-threats"/>
* [MS 6. Rate the Threats](https://msdn.microsoft.com/en-us/library/ff648644.aspx#c03618429_011)  Used in my talk ["Does Your Cloud Solution Look Like a Mushroom"](https://speakerdeck.com/binarymist/does-your-cloud-solution-look-like-a-mushroom) on slide
 * Risk = Likelihood * Impact
* Just as you would with any development features, create Product Backlog Items (PBI's) and order based on highest scoring risks.

 ![what to fix first](BinaryMist-Approach-To-Threat-Modeling-Assets/BobTheBuilder.png)
 <!---This is where the images live: https://raw.githubusercontent.com/wiki/binarymist/HolisticInfoSec-For-WebDevelopers/BinaryMist-Approach-To-Threat-Modeling-Assets/BobTheBuilder.png-->

Keep your eye on the [vulnerability advisories](https://web.nvd.nist.gov/view/vuln/search)

### 3. SSM Countermeasures
* [OWASP Countermeasure Identification](https://www.owasp.org/index.php/Application_Threat_Modeling#Countermeasure_Identification)
* [MS STRIDE provides countermeasures to identified threats](https://msdn.microsoft.com/en-us/library/ff648641.aspx#c02618429_005)
* [MS Threats and Countermeasures](https://msdn.microsoft.com/en-us/library/ff648641.aspx)

### 4. SSM Risks that Solution Causes

This is really dependent on the solution(s) you discover.

* Make sure before you test that you have written permission for all the areas that your about to test, documenting what could possibly go wrong.
* Make sure you have backups and that they work.
* Complacency?
* Spending too much on technological solutions and ignoring the fact that the person on the front desk can easily be tricked to reveal information an attacker needs or lower the defenses of a computer system. See the section on [People](#people).

### 5. SSM Costs and Trade-offs
I'm not here to do the work for you, but rather to help you do it.
> Give a man a fish and feed him for a day. Teach a man to fish and feed him for life

This is really dependent on the solution(s) you discover.

Counter-Measures costs - vs - Breach Costs

## 10,000' view and lower

Now that we've iterated on the 30,000' view, lets start honing in on the specific areas at a 10,000' view and lower.  
One of the defining factors between the 30,000' and 10,000' views is **when** the process is carried out. The 30,000' should be carried out up front and possibly at intervals during product development.  
The 10,000' view should be carried out each Sprint for each PBI as it's pulled into WIP.

As I'm sure you're aware, there are many books and resources devoted entirely to each of the following sections. At this stage, most of my recent experience has been around [Cloud/VPS](#cloud), [Network](#network) and [Web Applications](#web-application). I cut my teeth as a tester and software engineer in Mobile, but that was from 2002 - 2005. Technology has changed since then. The mistakes we're still making haven't.

The content in each of the following sections is going to be a little thin for starters. This is going to be a (WIP) living document.

<!--- Physical -->
<a name="physical"/>
![10,000' view of Physical Security](BinaryMist-Approach-To-Threat-Modeling-Assets/10000Physical.gif)

The area of physical security is often over looked, especially by technical people, although in most cases, it's the easiest and simplest to circumvent and also the easiest and simplest to mitigate.

### 1. SSM Asset Identification
Take results from [higher level Asset Identification](#1-ssm-asset-identification). Remove any that are not applicable. Add any newly discovered.

### 2. SSM Identify Risks
You can take the same process that we did at the [top level](#2-ssm-identify-risks), but abstract the ideas and then solidify them on physical components. Some of the ideas will work, some wont.

Many times physical security is good, but it's compromised by the people problem. My wife used to do a lot of commercial cleaning and every night she would come home with new stories about how people were the weakest link when it came to security. Most of the time when physical security is breached there actually is no security, because **people** have failed the design.

I'm also a qualified carpenter and as part of my job when I was practicing was often required to break into buildings when tenants had done the runner, so I know a few things about physical security as well. Even when doors and windows are locked, their security is fairly simple to compromise without damaging anything. Funnily enough, it was seldom required to force latches, bump or pick locks. There is always a path of least resistance, the lowest hanging fruit, because people are always the weakest link in any security solution.

<a name="physical-identify-risks-fortress-mentality"/>
#### Fortress Mentality (bla)
![Easy Widespread Easy Severe](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/easy-widespread-easy-severe.png)

We see the same analogy of the candy bar (fortress) running through many areas of security.  
“_Many organizations still adopt a fortress mentality, where everyone on the outside is bad and stuff on the inside is less dangerous_,” said Brian Krebs, author of the Krebs on Security blog. “_Years of experience has taught us that the biggest problems often stem from the fact that once something gets through the outer defenses, it’s often a cakewalk to move around the internal network unimpeded._”  
We not only see this principle applied to networks, but also physical security.

<a name="physical-identify-risks-internal-doors-and-cabinets-unlocked"/>
#### Internal Doors and Cabinets Left Unlocked
![Easy Common Easy Moderate](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/easy-common-easy-moderate.png)

Filing cabinets and other cupboards left unlocked or locked and keys or combinations put in obvious places.

<a name="physical-identify-risks-insecure-doors-windows"/>
#### Insecure Doors and/or Windows
![Easy Widespread Easy Severe](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/easy-widespread-easy-severe.png)

Open doors, open windows. Uninteresting right, because there seems to be little challenge to mitigate. So little challenge that the vulnerability often gets ignored. Believe it or not, but it's often the cleaners responsibility to lock doors, windows and set alarms. I've discussed some of these types of threat agents [here](http://blog.binarymist.net/2012/11/04/sanitising-user-input-from-browser-part-1/#threat-agents). Many places I've worked in have had double latched windows only single latched when I do the rounds just before I leave. It's very easy to pry a double latch window open from the outside that is single latched.

<a name="physical-identify-risks-computers-logged-in-unlocked"/>
#### Computers Logged in and Unlocked
![Easy Widespread Easy Severe](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/easy-widespread-easy-severe.png)

Computers logged in, not locked and even screens still turned on. Often with very sensitive material clearly displayed on the screens. This is very common. Again physical security is rendered useless due to the people problem.

<a name="physical-identify-risks-rfid"/>
#### RFID Tags
![Average Uncommon Easy Severe](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/average-uncommon-easy-severe.png)

Then there's all the RFID cards, tags for accessing buildings, elevators, car parks, etc. Again, relatively easily exploitable with [readers and cloners](http://proxmark3.com/products/PM3KIT/) which you can buy for varying prices or build your own.

<br>

Of course there are many more, but I'm running out of time, so I'm going to move on for now and hopefully come back to this.

### 3. SSM Countermeasures
<a name="physical-countermeasures-fortress-mentality"/>

#### Fortress Mentality
![Average](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/PreventionAVERAGE.png)

Harden internal attack vectors. BinaryMist takes the approach of [De-perimeterisation](http://blog.binarymist.net/2014/12/27/installation-hardening-of-debian-web-server/#fire-walling). That's   not relying on network firewalls or LAN segmentation. [Hardening every layer](http://blog.binarymist.net/2014/12/27/installation-hardening-of-debian-web-server/#fire-walling) (defense in depth) as though all other layers are weak and easily compromised. I've [blogged](http://blog.binarymist.net/2012/11/04/sanitising-user-input-from-browser-part-1/#defense-in-depth) and [spoken](http://blog.binarymist.net/presentations-publications/#whats-our-software-doing-with-all-that-user-input) about this on many occasions.

<a name="physical-countermeasures-internal-doors-and-cabinets-unlocked"/>
#### Internal Doors and Cabinets Left Unlocked
![Easy](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/PreventionEASY.png)

1. Education
2. Test that the education is taking effect.

<a name="physical-countermeasures-insecure-doors-windows"/>
#### Insecure Doors and/or Windows
![Very Easy](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/PreventionVERYEASY.png)

Similar to [Computers Logged in and Unlocked](#computers-logged-in-and-unlocked)

<a name="physical-countermeasures-computers-logged-in-unlocked"/>
#### Computers Logged in and Unlocked
![Easy](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/PreventionEASY.png)

Most of what you can do here comes down to the people problem:

1. Educating your workers
3. Creating a [culture](http://blog.binarymist.net/2014/04/26/culture-in-the-work-place/) that thinks about security and includes it as part of who they are
4. Test your workers. Measure the results. Make sure your investment is falling on fertile ground and actually taking root. Adjust your training and change techniques to address weak areas. Measure again. Keep iterating on this.
3. Again simple stuff, but from my experience, if your organisation falls into this bucket, until an attacker takes advantage of this, management seems blissfully unaware. So... If you see it, put your [change agent skills](http://blog.binarymist.net/2014/04/26/culture-in-the-work-place/#effecting-change) to work. This can take significant cultural change. Be patient and make that change move from ground up. It doesn't matter where you sit in the organisations hierarchy. If you don't really know where to start, I'd recommend grabbing a copy of [Fearless Change](http://blog.binarymist.net/2013/06/22/ideas-for-more-effective-meetings-and-presentations/). It's not about meetings and presentations by the way. I've gained a lot of insight on how to gently change organisations and bring big improvements in many areas. I'd also recommend [Nonviolent Communication](http://en.wikipedia.org/wiki/Nonviolent_Communication) by Marshall Rosenberg.

<a name="physical-countermeasures-rfid"/>
#### RFID Tags
![Average](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/PreventionAVERAGE.png)

There are at least a couple of strategies to deal with RFID tag cloning

1. Preventative.
    1. Multi-factor authentication. Fingerprint, PIN nuber or some other type of mechanism to verify that the person swiping the card/tag is actually the owner of it.
    2. There are all sorts of methods that the chip manufacturers and security community are using to make the cloning more costly in terms of time and effort.
2. Detecting, reacting when it does happen. Methods such as:
    1. writing a new random number on the tag's memory every time it's scanned. When a tag is scanned with the same id as another tag that's been issued a new random number which is also recorded by the back-end, the back-end knows there is a duplicate tag.
    2. Video surveillance of the area where front-end (tag) to back-end (reader) are made

Keep in mind though, as Bruce Schneier said: Detection works where prevention fails and detection is of no use without response.  
As part of Identify Risks, you'll need to apply the ranking techniques discussed in order to decide the Likelihood, Impact on what's important to your business and all the other factors that the threat modeling techniques walk you through.  
You can then use your ranking as input to the Countermeasures step. Thus helping you decide which, if any countermeasures are worth implementing.

### 4. SSM Risks that Solution Causes
> Are there any? If so what are they?

### 5. SSM Costs and Trade-offs
> An exercise for the reader. What are they?


<!--- IoT -->
<a name="iot"/>
![10,000' view of IoT Security](BinaryMist-Approach-To-Threat-Modeling-Assets/10000IoT.gif)

_Todo_
<!--- Mobile -->
<a name="mobile"/>
![10,000' view of Mobile Security](BinaryMist-Approach-To-Threat-Modeling-Assets/10000Mobile.gif)

_Todo_
Some resources to start with:  
https://bluebox.com/business/bluebox-and-nist-addressing-mobile-threats/  
https://media.blackhat.com/bh-us-12/Briefings/C_Miller/BH_US_12_Miller_NFC_attack_surface_WP.pdf

<!--- People -->
<a name="people"/>
![10,000' view of People Security](BinaryMist-Approach-To-Threat-Modeling-Assets/10000People.gif)

Like the section on [Physical](#physical) security, the people problem is often over-looked, not only by technical people this time, but by all. For a proficient social engineer, it's generally fairly easy to craft and execute attacks. Although not quite as easy and simple as walking through the front door that's left open. With a little patience, practice and the right frame of mind, the majority of people can be played successfully, even those that are very aware.

Why is it often over-looked? A couple of reasons I can think of.

1. It's too simple
2. Many of us don't like to put the spot-light on ourselves and look deep inside to try and find what makes us tick, what our flaws look like, why they exist, how we can re-architect the affected areas and in some cases work around them, but being aware of them. There is often real pain when we start poking and prodding at our inner weak areas.

As with many other attacks, this is often one that is a key component of a larger attack. 

### 1. SSM Asset Identification
Take results from [higher level Asset Identification](#1-ssm-asset-identification). Remove any that are not applicable. Add any newly discovered.

### 2. SSM Identify Risks
Risks based on the failures of people present a very different set of attack vectors than any others mentioned in this material. People are both complex, complicated and our personalities are full of faults just waiting to be compromised, thus the approach at finding vulnerabilities is quite different.  
You can still use some of the processes from [2. SSM Identify Risks](#2-ssm-identify-risks), but the outcomes can look quite different.  
I find the [Threat agents cloud](#threat-agents) and [Likelihood and impact](#likelihood-and-impact) diagrams still quite useful. Also [MS 5. Document the Threats](#ms-5-document-the-threats), [OWASP Risk Rating Methodology](#owasp-risk-rating-methodology) and the [intel-threat-agent-library](#intel-threat-agent-library) as they're technology agnostic.  
[OWASP Ranking of Threats](#owasp-ranking-of-threats), [MS 6. Rate the Threats](#ms-6-rate-the-threats)  and DREAD to a degree are useful.

People are the strongest point in a security process, they are often also the weakest.

<a name="people-identify-risks-phone-calls"/>
#### Phone calls
![Average Common Average Severe](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/average-common-average-severe.png)

With practice this can become reasonably easy to pull off, also with very little risk. Plus the social engineer (SE) can practice, practice, practice until they get the results they're looking for. If at first they don't succeed, then they can simply hangup and try again in a few days. Each attempt improving on what let them down last time.  
As mentioned in Bruce Schneier's Beyond Fear: Convicted hacker Kevin Mitnick testified before Congress in
2000 about social engineering. “I was so successful in that line of attack that I rarely had to resort to a technical attack,” he said. “Companies can spend **millions of dollars toward technological protections**, and that’s wasted if somebody can basically call someone on the telephone and either convince them to do something on the computer that lowers the computer’s defenses or reveals the information they were seeking.”  
The government that imprisoned Kevin Mitnick for nearly five years, later [sought his advice](http://www.politechbot.com/p-00969.html) about how to keep its own networks safe from intruders.

<a name="people-identify-risks-favour-for-a-favour"/>
#### Favour for a Favour
![Easy Common Average Severe](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/easy-common-average-severe.png)

These attacks are the easiest to carry out on:

* new people
* people with limited computer knowledge and skills, as they probably won't realise what value exists on the computer or network for the person that's just apparently helped them out

<a name="people-identify-risks-the-new-employee"/>
#### The new employee
![Easy Common Average Severe](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/easy-common-average-severe.png)

New employees won't intuitively know a lot of people in the organisation yet. They won't yet understand the hierarchical relationships and processes. They won't be aware of the security policies and culture in force. They'll be as keen as can be to make good impressions with everyone they relate with.

<a name="people-identify-risks-we-have-a-problem"/>
#### We Have a Problem
![Average Common Average Severe](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/average-common-average-severe.png)

An excellent way of gaining additional trust is to fix the problem that doesn't exist. Lead the victim to believe that there's a problem that will stop them from getting there work done in some way. Request a little information. Fix the problem that never existed. Victim verifies that there is no longer a problem. Request additional sensitive information. Using the fact that you just did a favour for the victim to elicit what you're after.

<a name="people-identify-risks-its-just-the-cleaner"/>
#### It's Just the Cleaner
![Easy Common Easy Severe](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/easy-common-easy-severe.png)

Grab your self a cleaners uniform and you've got access to just about everything within an organisation. It really is that simple. Often when my wife was doing commercial cleaning and she walked into a room at 20:00 - 21:00 with a few developers left working away. They would sometimes be surprised because they hadn't been told that the cleaners were comming, let-a-lone, who they were. The response would usually go something like "Oh, it's just the cleaners". Why? Because they had their free pass... a cleaners uniform, maybe a broom or vacume cleaner or mop.

<a name="people-identify-risks-come-on-in-sir"/>
#### Come On In Sir
![Easy Common Easy Severe](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/easy-common-easy-severe.png)

Two effective ways at getting into a work premises.

1. Mingle in with a crowd of people returning from a lunch break. You'll always get through the locked front door.
2. Wait in the car park until you see someone close to the front door (inside or outside) and carry a large heavy **looking** box toward the door. 99% of the time, they will open the door for you. Just make sure you have thought about all possible questions that may get fired at you and have well researched answers ready to respond with.

### 3. SSM Countermeasures

<a name="people-countermeasures-phone-calls"/>
#### Phone calls
![Difficult](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/PreventionDIFFICULT.png)

Even the most technically and security focussed people can be played.

Focus on the low hanging fruit. Social Engineering attacks via phone calls is definitely one of the lowest. Using the output from the various risk rating and ranking of threats from [2 SSM Identify Risks](#2-ssm-identify-risks) will help you realise this.  
Make sure that people being trusted are trustworthy. Test them. Most attacks target trusted people because they have something of value. Make sure the amount of value they have access to is in proportion to how trustworthy they actually are. Don't assume. Educate (train) and test employees. Make sure they are well compensated. Do what ever it takes to keep their levels of passion and engagement high. People with these qualities will be far more likely to succeed in recognising and warding off attacks.

<a name="people-countermeasures-favour-for-a-favour"/>
#### Favour for a Favour
![Average](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/PreventionAVERAGE.png)

If someone you don't know does you a favour then asks for a favour. You're probably being played. Get suspicious. Start thinking hard about what they're actually asking for. 

<a name="people-countermeasures-the-new-employee"/>
#### The new employee
![Average](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/PreventionAVERAGE.png)

All employees must be educated in that they should never reveal their passwords. It doesn't matter who to. If a password is asked for, suspicions should be instantly raised to finding out the identity of the requester, as they're obviously malicious or extremely in-informed. This is often a good candidate to practise reverse social engineering on the requester, finding out as much about the person and what they're after as possible without raising suspicions that their disguise has been identified.

<a name="people-countermeasures-we-have-a-problem"/>
#### We Have a Problem
![Average](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/PreventionAVERAGE.png)

Many of the social engineering attacks put a focus on a problem that doesn't exist, but sounds very real. If the pretend problem could stop the victim from getting their work done, that'll provide more leverage and more willingness on the part of the victim to give up sensitive data that they otherwise wouldn't.

<a name="people-countermeasures-its-just-the-cleaner"/>
#### It's Just the Cleaner
![VeryEasy](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/PreventionVERYEASY.png)

1. Think. Respect your workers. Provide them with the visibility as to who is allowed access to where and when.
2. Train your workers
3. Test them. Send some randome in without telling your workers and see what happens. Adjust your training to suite

<a name="people-countermeasures-come-on-in-sir"/>
#### Come On In Sir
![Average](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatTags/PreventionAVERAGE.png)

<br>

All of these attacks requre: Train -> Test -> Repeat

Creating an organisation wide single point of contact that can process all security related concerns will help to see when an attack is in progress, as in most cases, the attacker(s) will be making multiple attempts to preload and elicit sensitive information. Often from multiple targets. Emphasise that employees should contact that single point at even the slightest feeling of something being a bit suspicious.

If you took the people out of the security equation, there would be no insecurities. People are the source of (I'm fairly sure) all of the security issues we face today. So realistically, this is where we need to focus most of our attention. Education, establishing cultures of people that understand the issues, are prepared to and expect to be played and can and do react appropriately. 


### 4. SSM Risks that Solution Causes
Often the modern thinking is that we can replace flawed people with technology. People are resilient and dynamic. They can spot a threat they've never seen before and defend against it. Computers can only defend against what they've been programmed to defend against. Technological defenses are brittle. It's the role of technology to support humans to make good decisions.

Employees can get complacent with training, unless they are faced with very real simulations. Get creative, establish a base line training for all and additional training for areas of specialisation and extra trust. 

### 5. SSM Costs and Trade-offs
> An exercise for the reader. What are they?

### Additional Resources
The following books have been influential for me and the above content should reflect that. They are very insightful and well worth the investment.

* The Social Engineer's Playbook: A Practical Guide to Pretexting by Jeremiah Talamantes
* Social Engineering: The Art of Human Hacking by Christopher Hadnagy
* The Art Of Deception by Kevin Mitnick
* Chapter 10 of Beyond Fear by Bruce Schneier
* Gray Hat Hacking The Ethical Hacker's Handbook

<!--- cloud -->
<a name="cloud"/>
![10,000' view of Cloud and In-house Cloud Security](BinaryMist-Approach-To-Threat-Modeling-Assets/10000Cloud.gif)

See [VPS](#vps), as it's similar enough for intents and purposes.


<!--- VPS -->
<a name="vps"/>
![10,000' view of VPS Security](BinaryMist-Approach-To-Threat-Modeling-Assets/10000VPS.gif)

I usually advocate bringing VPS(s) in-house where you have control.

### 1. SSM Asset Identification
Take results from [higher level Asset Identification](#1-ssm-asset-identification). Remove any that are not applicable. Add any newly discovered.

### 2. SSM Identify Risks
Go through same process as we did at the [top level](#2-ssm-identify-risks), but for your VPS(s).
* [MS Host Threats and Countermeasures](https://msdn.microsoft.com/en-us/library/ff648641.aspx#c02618429_007)

In terms of security, unless your provider is [Swiss](http://www.computerweekly.com/news/2240187513/Is-Switzerland-turning-into-a-cloud-haven-in-the-wake-of-Prism-scandal), you give up so much when you forfeit your system(s) to an external provider. I cover this in my talk ["Does Your Cloud Solution Look Like a Mushroom"](http://blog.binarymist.net/presentations-publications/#does-your-cloud-solution-look-like-a-mushroom).

* If you don't own your VPS(s), you will have very limited security, visibility and control over the infrastructure.
* Limited (at best) visibility into any hardening process your CSP takes. Essentially you "Get what you're given".
* Cloud and hosting providers are in many cases forced by governments and other agencies to give up your secrets. It's very common place now and you may not even know it’s happened. Swiss providers may be the exception here.
* What control do you have that if you're data in the cloud has been compromised you actually know about it and can invoke your incident response team(s) and procedures?
* Cloud and hosting providers are readily giving up your secrets to government organisations and the highest bidders. In many cases you won't know about it.
* Your provider may go out of business and you may get little notice of this.
* Providers are outsourcing their outsourced services to several providers deep. They don't even have visibility themselves. Control is lost.
* \> distribution = > attack surface. Where is your data? Where are your VM images running from? Further distributed on iSCSI targets? Where are the targets?
* Your provider knows little (at best) about your domain, how you operate, or what you have running on their system(s). How are they supposed to protect you if they have no knowledge of your domain?

### 3. SSM Countermeasures
* [MS Host Threats and Countermeasures](https://msdn.microsoft.com/en-us/library/ff648641.aspx#c02618429_007)

Bringing your VPS(s) in-house provides all the flexibility/power required to mitigate just about all the risks due to outsourcing to a cloud or hosting provider. Cloud offerings are often more expensive in monetary terms for medium to large environment.


_Todo_: Populate from my cloud talk based on own infrastructure

### 4. SSM Risks that Solution Causes
> Are there any? If so what are they?

* Just beware that if your intending to break the infrastructure or even what's running on your VPS(s) if they're hosted on someone else's infrastructure, that you make sure you have all the tests you intend to carry out documented including what could possibly go wrong, accepted and signed by your provider. Good luck with this. That's why I usually recommend self hosting.
* Keep in mind: that if you don't break your system(s), someone else will.
* Possible time constraints: It takes time to find skilled workers, gain expertise, setup and configure.
* Many of the points I've raised around VPS hardening require maintenance.

### 5. SSM Costs and Trade-offs
> An exercise for the reader. What are they?


<!--- Network -->
<a name="network"/>
![10,000' view of Network Security](BinaryMist-Approach-To-Threat-Modeling-Assets/10000Network.gif)

### 1. SSM Asset Identification
Take results from [higher level Asset Identification](#1-ssm-asset-identification). Remove any that are not applicable. Add any newly discovered.

### 2. SSM Identify Risks
Go through same process as we did at the [top level](#2-ssm-identify-risks), but for the network.
* [MS Network Threats and Countermeasures](https://msdn.microsoft.com/en-us/library/ff648641.aspx#c02618429_006)
* For infrastructure scanning use OpenVAS which is a free fork from Nessus after the tool went proprietary in 2005. _Todo_
* Discuss common network vulnerabilities and mitigations. _Todo_  
  NID/PS's, Routing configurations, all my documented
* [MiTM with ARP spoofing](http://blog.binarymist.net/2015/04/25/web-server-log-management/#mitm) _Todo_  
  [With TLS](http://frishit.com/tag/ettercap/) + provide [mitigations](http://www.jaringankita.com/blog/defense-arp-spoofing)

### 3. SSM Countermeasures
* [MS Network Threats and Countermeasures](https://msdn.microsoft.com/en-us/library/ff648641.aspx#c02618429_006)

### 4. SSM Risks that Solution Causes
> Are there any? If so what are they?

### 5. SSM Costs and Trade-offs
> An exercise for the reader. What are they?

## Wireless
A really large can of worms

_Todo_

<!--- Web Application -->
<a name="web-application"/>
![10,000' view of Web Application Security](BinaryMist-Approach-To-Threat-Modeling-Assets/10000WebApp.gif)

### Development Practices

Let's look at some of the practices we can use as developers to lift the level of security within our software.

#### Security Test-Driven Development (STDD)

![red green refactor](BinaryMist-Approach-To-Threat-Modeling-Assets/red_green_refactor.jpg)

What's so good about STDD and SBDD (B's Behaviour) is that it roles up Specifications, Design, Implementation and Verification all into one process. Driving development with tests is not about testing right? It's about creating code that's testable. Testable code is inherently well designed and gives us the ability to reason about the state at any given time.  
OpenSSL Heartbleed and Apples Goto Fail could have been prevented if (S)TDD was used. Check out Mike Bland's [excellent study and POC](http://martinfowler.com/articles/testing-culture.html).

You're chosen BDD framework of choice (language specific), putting legs to your test conditions with automatible "Given, When, Then's".

Selenium 2 (WebDriver) for UI tests.

OWASP ZAP API

_Todo_: Lets show how this is done.

#### Code Review

https://github.com/RetireJS/retire.js
http://retire.insecurity.today/


      
#### Hand-crafted Penetration Testing

As previously discussed, this can be costly when performed late in a projects life cycle, so by automating as much as possible, including high level scans which help to identify starting points to attack, it leaves the developers to do what they do best. Get creative. There is no reason why developers can not take even some of the manual penetration testing effort on as part of their daily development practices. In fact in most teams I've lead, this has been exactly how we've worked.  

Some developers gravitate toward security more than others, so it's important to have at least a none zero number of developers with a security focus within each team to:
 1. take the lead on the security front
 2. mentor and pass on their knowledge and passion to others

### 1. SSM Asset Identification
Take results from [higher level Asset Identification](#1-ssm-asset-identification). Remove any that are not applicable. Add any newly discovered.

### 2. SSM Identify Risks
Go through same process as we did at the [top level](#2-ssm-identify-risks), but for Web Application.
* [MS Application Threats and Countermeasures](https://msdn.microsoft.com/en-us/library/ff648641.aspx#c02618429_008)
* WebRTC _Todo_ http://blog.beefproject.com/2015/01/hooked-browser-meshed-networks-with.html  
  http://blog.beefproject.com/2015/01/hooked-browser-meshed-networks-with_26.html
* SQLi: One of the simplest and quickest vulnerabilities to fix, yet it's still top of the hit lists.  
  _Todo_: Lets hammer this home some more.

<a name="web-application-identify-risks-consuming-open-source"/>
#### Consuming Open Source

This is where A9 (Using Components with Known Vulnerabilities) of the 2013 OWASP Top 10 comes in.
Governance around which open source libraries you can use.  
Legal review: checking licenses, scanning the code for vulns, manual code review.  
Should be a list containing all the libraries you can use. If not on the list, make request and it should go through the same process.  
Once the libraries are in your product they should become as part of your own code so that they get the same rigor over them as any of your other code.  
There needs to be automated validation that runs over the code base to check that nothing that's not on the approved list is included.  
Dibbe Edwards [discusses](https://soundcloud.com/owasp-podcast/dibbe-edwards-devops-and-open-source-at-ibm) how they do it at IBM.  


### 3. SSM Countermeasures
* For NodeJS developers: Keep your eye on the [nodesecurity advisories](https://nodesecurity.io/advisories)
* Sanitising User Input _Todo_:
* Untrusted Crypto (Web Crypto API). Is this really a good idea? _Todo_
 * https://www.hackinparis.com/node/309
 * http://tonyarcieri.com/whats-wrong-with-webcrypto
* AppSensor: Refer to presentation slide
* [Defeating XSS with CSP](http://www.slideshare.net/fmarier/owaspnzday2012): _Todo_
* Subresource Integrity. Also check the http://www.w3.org/TR/SRI/ _Todo_
* HTTP Strict Transport Security Preload _Todo_

* [MS Application Threats and Countermeasures](https://msdn.microsoft.com/en-us/library/ff648641.aspx#c02618429_008)
* WAF's _Todo_: Take from blog posts + etc.

<a name="web-application-countermeasures-consuming-open-source"/>
#### Consuming Open Source
Leverage RetireJS

### 4. SSM Risks that Solution Causes
> Are there any? If so what are they?

### 5. SSM Costs and Trade-offs
> An exercise for the reader. What are they?




### Additional Resources

* [MS Security Development Lifecycle](http://www.microsoft.com/en-us/SDL/process/design.aspx) is actually pretty good.
* Although not specifically referred to in this model, the [Building Security In Maturity Model (BSIMM)](https://www.bsimm.com/online/) resources are very helpful. They don't really tell you how to implement secure software, but they do provide scales to measure the maturity of your development processes on many dimensions.