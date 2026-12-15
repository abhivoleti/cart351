Combination Of Feedback1&2

**Journal, By: Nat**

The Journal is an interesting take on traditional journaling, shifting the focus from simply documenting one's thoughts to examining the process of writing itself. It keeps track of writing duration, keystrokes, frequently used nouns, emotional language, and an overall analysis of the entry through NLP. What I find particularly creative is how it uses the spacy API to interpret the language and emotional tone of something as personal as a journal entry. It almost turns an otherwise private and subjective activity into something that can be observed and analyzed through data. I think there's a lot of potential in this concept, especially if it were made public and could anonymously gather and publish collective statistics about people's writing habits and emotional patterns. I could also see it being incorporated into therapeutic journaling applications, offering another perspective on the writer's emotional state that might not be immediately apparent from the entry itself.


The second version takes the concept a step further by introducing a scoring system for negative language, assigning certain words a numerical value, such as 0.6. Although I find this an interesting addition, I started questioning whether seeing these scores only after submitting an entry is necessarily the most effective approach. For instance, I went into the exercise genuinely wanting to write something positive, but occasionally slipped into using negative language without even realizing it. I would have appreciated being able to recognize those patterns as I was writing, rather than discovering them afterwards. It would make the experience feel less like submitting a test and receiving a grade, and more like an opportunity to become conscious of my language and make adjustments in the moment. Another feature I would love to see is the introduction of different game modes or writing challenges. For example, having to write an entry without hesitation, incorporating a certain number of emotional words, or challenging yourself to maintain a particular tone throughout the entry. I think this could make journaling a much more interactive experience while encouraging people to experiment with their language and become more aware of how they express themselves.

**CATCLAIM, By:Philippe Beauchemin & Nou Noune (Amélie Barrette)**


CATCLAIM is an interactive 3D world where users can upload pictures of their cats and add them to a shared environment. Built with Flask and Three.js, the project allows visitors to explore a simple, nostalgic-looking world while contributing their own images to a growing collection. Each submission is stored on the server and retrieved so that other visitors can see it.
I really enjoyed the visual aesthetic. The bright green ground, blue sky and simplistic blocks reminded me of classic Roblox around 2012, which made the experience feel nostalgic. I also loved how unpredictable the submissions were. Despite asking specifically for cats, people uploaded all sorts of things, which made the experience even funnier.
I also found an interesting connection to Onuoha's reading: the project demonstrates how collected data doesn't always reflect what was originally requested. The users ultimately decide what gets contributed, rather than the system having complete control over the collection.
I think the environment could benefit from having more submissions, since only the first 16 cats currently appear. I also wish the images retained their original placement after refreshing the page, making the environment feel more permanent.
It would be interesting to save each cat's placement coordinates alongside its image in a JSON file or database. This way, the wall could gradually become a collective artwork shaped by everyone who visits. Adding little name tags to each submission could also give the contributions a more personal touch.

 **Data Collection & Concrete Wall (Philippe Beauchemin)**


The project explores digital surveillance through a website that collects visitors' browsing information, such as their location, time and open tabs. This information is processed through an algorithm and translated into visual changes on a concrete wall. As more people visit, the artwork gradually evolves, eventually becoming a physical print accompanied by the information collected from its visitors.
I really enjoyed how the project transforms something as intangible as personal data into a physical artwork. It reminded me that our digital activity doesn't simply disappear into the internet; it can be collected, processed and repurposed into something entirely different. I particularly liked the contrast between concrete, which represents permanence, and digital information, which is constantly changing. I also think having both a website and a physical installation gives the project another layer of meaning.
I wish the visual progression was more noticeable. Since the artwork changes with every new visitor, some of those transformations could easily go unnoticed. I think seeing the accumulation of data in real time would make the experience much more engaging.
I think introducing a time-lapse or GIF showing the wall's evolution would be a great addition. It would allow visitors to witness how each interaction contributes to the final artwork. I'd also love to see the project projected onto an actual concrete wall in an exhibition space, further blurring the boundary between digital and physical art.


**The Confession Oracle, By: Jeanyt**


An interactive fortune teller where users exchange anonymous confessions with strangers. Visitors submit a secret or regret and receive someone else's confession as their fortune. Built with Flask, the project stores submissions and randomly retrieves them, tracking how many times each confession has been echoed.
I loved the unpredictability of receiving a stranger's confession and interpreting it as my own fortune. The medieval writing style also gives the project a lot of personality. Interestingly, I found myself trying to identify who wrote certain confessions based on little details, which made me question how anonymous these submissions really are.
I wish the fortune-telling aspect went a little further. Sometimes it feels more like browsing anonymous messages than receiving an actual fortune.
It would be interesting if the Oracle interpreted each confession and transformed it into a personalized prediction rather than simply displaying someone else's words.


The second version introduces 100 terms and conditions, personal questions and hidden behavioural tracking. The website records scrolling patterns, hesitation and time spent answering questions. At the end, users receive a receipt revealing what was collected, alongside an Oracle verdict. It also introduces MongoDB and a collective wall where confessions accumulate over time
I think the biggest improvement is how the project makes surveillance part of the experience itself. I especially enjoyed the contrast between the humorous terms and the slightly unsettling realization that everything was actually being tracked. The receipt was a clever way of revealing just how much information we unknowingly give away.
Some of the floating confessions overlap with the receipt and verdict, making them difficult to read. I also wish the Oracle's predictions were more varied rather than relying on a few repeated responses.
I'd love to see the collected behavioural data actually influence the fortune someone receives. For example, hesitation or answers could determine which confession gets returned, making the Oracle feel much more personal and unsettling.