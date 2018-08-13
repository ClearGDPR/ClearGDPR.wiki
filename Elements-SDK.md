1. https://gdpr-info.eu/art-13-gdpr/ Most of required information can be provided in Terms and Privacy Policy. But, controller needs to receive subjects consent. Element can be a simple checkbox. For more complex scenarios checkbox can trigger modal with more granular settings, like a types of processing and ability to give consent only for specific processing types. Level of granularity is a topic to discuss - it may be possible for Subject to choose what data piece to process, how to process this data piece, what processors allowed to process. But, for the alpha version it is better to implement very basic scenario.

2. https://gdpr-info.eu/art-15-gdpr/ It is mostly recall of the article 13 o most of this can be covered by Terms and Privacy Policy. Don't really think it is necessary to have any SDK element for this.

3. https://gdpr-info.eu/art-16-gdpr/ Declare data attributes and their types in the config file, use this config from Controller API. Provide API endpoint to get this configuration. SDK Element should accept current data and render form using configuration received from server.

4. https://gdpr-info.eu/art-17-gdpr/ Can be as simple as button which triggers confirmation modal. Is already implemented in Element SDK. Probably it makes sense to allow some level of granularity, so Subject can choose what data he/she wants to be erased. But, for the alpha version it is better to make it as easy as possible - erase all data.

5. https://gdpr-info.eu/art-18-gdpr/ It seems that element from the (1) can be used here. Probably it makes sense to ask Subject about reason why does he/she want to restrict processing - provide a list of options to choose from.

6. https://gdpr-info.eu/art-20-gdpr/ This topic is a bit confusing and right now we have 2 ways to achive the same goal. One is a button element which allows to download data in json format. Another one is an interface to generte an infinite number of URLs, each one is endpoint do download the same data in the same format. Probably we need to think more and leave only one. The nice option would be to allow subject to choose in what format he/she wants to get the data.

7. https://gdpr-info.eu/art-21-gdpr/ The difference between objection and restriction(5) is not really clear. Using both of these rights subject can achive the same goal - stop he's/she's data processing. So it is not clear enough is it necessary or not to have SDK element for this.

8. https://gdpr-info.eu/art-22-gdpr/ It also looks like a processing type option listed in the (1). It says that 

> the data controller shall implement suitable measures to safeguard the data subject’s rights and freedoms and legitimate interests, at least the right to obtain human intervention on the part of the controller, to express his or her point of view and to contest the decision.

Maybe ClearGDPR can provide some solution for this, but, at this moment it is not clear what it could be.
