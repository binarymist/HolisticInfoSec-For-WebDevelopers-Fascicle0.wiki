Target Audience:
* Software Architects
* Software Developers/Engineers
* Product Owners

If your looking to save money and save face due to potential embarrassment because your business assets have been compromised, continue reading. If your looking to become better at delivering secure solutions, continue reading.

Traditionally security has often been applied at the end of projects where it's most costly in the development life cycle to re-design and re-deploy. This is why security, in fact quality in general, is often seen as being to expensive and corners are cut.

Moving much of the focus of labour intensive and costly security assessments and tests being performed by deeply specialised security consultants to automated approaches that can be crafted by the Development Team within each Sprint.

The processes and practices I'm going to introduce will help you reduce (the most likely to be compromised) security defects at the earliest possible point in time. Right where they are introduced. Iterate on Design -> Build -> Break, at every point of the development life cycle. Including within each Sprint for each Product Backlog Item (PBI) that's pulled into work in progress (WIP). We become good at what we do by failing fast in development, fixing it, then trying again. This same strategy applies to all areas of life.  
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

 ![threat agents opponents](BinaryMist-Approach-To-Threat-Modeling-Assets/ThreatAgents.png)

 Then think about some of the relationships the target business depends on...  
How they could be leaking IP.

 ![how might your threat agents gain access](BinaryMist-Approach-To-Threat-Modeling-Assets/LikelihoodAndImpact.png)

* [MS 5. Document the Threats](https://msdn.microsoft.com/en-us/library/ff648644.aspx#c03618429_010)
* [OWASP Risk Rating Methodology](https://www.owasp.org/index.php/OWASP_Risk_Rating_Methodology) Used in my talk ["Does Your Cloud Solution Look Like a Mushroom"](https://speakerdeck.com/binarymist/does-your-cloud-solution-look-like-a-mushroom) on slides
 * Likelihood "Threat Agent Factors"
 * Likelihood "Vulnerability Factors"
 * Impact    "Technical Factors"
 * Impact    "Business Factors"  

  and the [Intel Threat Agent Library](http://www.sbs.ox.ac.uk/cybersecurity-capacity/system/files/Intel%20-%20Threat%20Agent%20Library%20Helps%20Identify%20Information%20Security%20Risks.pdf)
* [OWASP Threat Analysis](https://www.owasp.org/index.php/Application_Threat_Modeling#Threat_Analysis)
* [OWASP Ranking of Threats](https://www.owasp.org/index.php/Application_Threat_Modeling#Ranking_of_Threats)
* [MS 6. Rate the Threats](https://msdn.microsoft.com/en-us/library/ff648644.aspx#c03618429_011)  Used in my talk ["Does Your Cloud Solution Look Like a Mushroom"](https://speakerdeck.com/binarymist/does-your-cloud-solution-look-like-a-mushroom) on slide
 * Risk = Likelihood * Impact
* Just as you would with any development features, create Product Backlog Items (PBI's) and order based on highest scoring risks.

 ![what to fix first](BinaryMist-Approach-To-Threat-Modeling-Assets/BobTheBuilder.png)
 <!---This is where the images live: https://raw.githubusercontent.com/wiki/binarymist/HolisticInfoSec-For-WebDevelopers/BinaryMist-Approach-To-Threat-Modeling-Assets/BobTheBuilder.png-->


### 3. SSM Countermeasures
* [OWASP Countermeasure Identification](https://www.owasp.org/index.php/Application_Threat_Modeling#Countermeasure_Identification)
* [MS STRIDE provides countermeasures to identified threats](https://msdn.microsoft.com/en-us/library/ff648641.aspx#c02618429_005)
* [MS Threats and Countermeasures](https://msdn.microsoft.com/en-us/library/ff648641.aspx)

### 4. SSM Risks that Solution Causes
> An exercise for the reader.
Really dependent on the solution.

* Make sure before you test that you have written permission for all the areas that your about to test, documenting what could possibly go wrong.
* Make sure you have backups and that they work.



### 5. SSM Costs and Trade-offs
> An exercise for the reader.
Really dependent on the solution.

Counter-Measures costs - vs - Breach Costs

Now that we've iterated on the 30,000' view, lets start honing in on the specific areas at a 10,000' view and lower...

## 10'000' view and lower

![10,000' view of Physical Security](BinaryMist-Approach-To-Threat-Modeling-Assets/10000Physical.gif)

Todo

![10,000' view of IoT Security](BinaryMist-Approach-To-Threat-Modeling-Assets/10000IoT.gif)

Todo

![10,000' view of Mobile Security](BinaryMist-Approach-To-Threat-Modeling-Assets/10000Mobile.gif)

Todo

![10,000' view of People Security](BinaryMist-Approach-To-Threat-Modeling-Assets/10000People.gif)

Todo

![10,000' view of Cloud and In-house Cloud Security](BinaryMist-Approach-To-Threat-Modeling-Assets/10000Cloud.gif)

Todo

![10,000' view of VPS Security](BinaryMist-Approach-To-Threat-Modeling-Assets/10000VPS.gif)

Todo


<!--- Network -->
![10,000' view of Network Security](BinaryMist-Approach-To-Threat-Modeling-Assets/10000Network.gif)

### 1. SSM Asset Identification
Take results from [higher level Asset Identification](#1-ssm-asset-identification). Remove any that are not applicable. Add any newly applicable.

### 2. SSM Identify Risks
Go through same process as we did at the [top level](#2-ssm-identify-risks), but for the network.
* [MS Network Threats and Countermeasures](https://msdn.microsoft.com/en-us/library/ff648641.aspx#c02618429_006)
* For infrastructure scanning use OpenVAS which is a free fork from Nessus after the tool went proprietary in 2005. Todo
* Discuss common network vulnerabilities and mitigations. Todo  
  NID/PS's, Routing configurations

### 3. SSM Countermeasures   
* Sanitising User Input Todo:
* Untrusted Crypto (Web Crypto API). Is this really a good idea? Todo
 * https://www.hackinparis.com/node/309
 * http://tonyarcieri.com/whats-wrong-with-webcrypto
* AppSensor: Todo
* [Defeating XSS with CSP](http://www.slideshare.net/fmarier/owaspnzday2012): Todo
* Subresource Integrity. Also check the http://www.w3.org/TR/SRI/ Todo
* HTTP Strict Transport Security Preload Todo

* [MS Application Threats and Countermeasures](https://msdn.microsoft.com/en-us/library/ff648641.aspx#c02618429_008)
* WAF's Todo: Take from blog posts + etc.

### 4. SSM Risks that Solution Causes
> Are there any? If so what are they?

### 5. SSM Costs and Trade-offs
> An exercise for the reader. What are they?


<!--- Web Application -->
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

Todo: Lets show how this is done.

#### Code Review

#### Consuming Open Source

Governance around which open source libraries you can use.  
Legal review: checking licenses, scanning the code for vulns, manual code review.  
Should be a list containing all the libraries you can use. If not on the list, make request and it should go through the same process.  
Once the libraries are in your product they should become as part of your own code so that they get the same rigor over them as any of your other code.  
There needs to be automated validation that runs over the code base to check that nothing that's not on the approved list is included.  
Dibbe Edwards [discusses](https://soundcloud.com/owasp-podcast/dibbe-edwards-devops-and-open-source-at-ibm) how they do it at IBM.
      
#### Hand-crafted Penetration Testing

As previously discussed, this can be costly when performed late in a projects life cycle, so by automating as much as possible, including high level scans which help to identify starting points to attack, it leaves the developers to do what they do best. Get creative. There is no reason why developers can not take even some of the manual penetration testing effort on as part of their daily development practices. In fact in most teams I've lead, this has been exactly how we've worked.  

Some developers gravitate toward security more than others, so it's important to have at least a none zero number of developers with a security focus within each team to take the lead on the security front, mentor and pass on their passion to others.

### 1. SSM Asset Identification
Take results from [higher level Asset Identification](#1-ssm-asset-identification). Remove any that are not applicable. Add any newly applicable.

### 2. SSM Identify Risks
Go through same process as we did at the [top level](#2-ssm-identify-risks), but for Web Application.
* [MS Application Threats and Countermeasures](https://msdn.microsoft.com/en-us/library/ff648641.aspx#c02618429_008)
* WebRTC Todo http://blog.beefproject.com/2015/01/hooked-browser-meshed-networks-with.html  
  http://blog.beefproject.com/2015/01/hooked-browser-meshed-networks-with_26.html
* [MiTM with ARP spoofing](http://blog.binarymist.net/2015/04/25/web-server-log-management/#mitm) Todo  
  [With TLS](http://frishit.com/tag/ettercap/) + provide [mitigations](http://www.jaringankita.com/blog/defense-arp-spoofing)

### 3. SSM Countermeasures   
* Sanitising User Input Todo:
* Untrusted Crypto (Web Crypto API). Is this really a good idea? Todo
 * https://www.hackinparis.com/node/309
 * http://tonyarcieri.com/whats-wrong-with-webcrypto
* AppSensor: Todo
* [Defeating XSS with CSP](http://www.slideshare.net/fmarier/owaspnzday2012): Todo
* Subresource Integrity. Also check the http://www.w3.org/TR/SRI/ Todo
* HTTP Strict Transport Security Preload Todo

* [MS Application Threats and Countermeasures](https://msdn.microsoft.com/en-us/library/ff648641.aspx#c02618429_008)
* WAF's Todo: Take from blog posts + etc.

### 4. SSM Risks that Solution Causes
> Are there any? If so what are they?

### 5. SSM Costs and Trade-offs
> An exercise for the reader. What are they?




### Additional Resources

* [MS Security Development Lifecycle](http://www.microsoft.com/en-us/SDL/process/design.aspx) is actually pretty good.
* Although not specifically referred to in this model, the [Building Security In Maturity Model (BSIMM)](https://www.bsimm.com/online/) resources are very helpful. They don't really tell you how to implement secure software, but they do provide scales to measure the maturity of your development processes on many dimensions.