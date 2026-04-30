### 1.C.2.1 OKR 2 Objective and Key Result

The selected OKR is the product speed. For each uploaded video, the product must output its analysis within 3 seconds, while achieving at least 95% confidence that the uploaded video is AI-generated. Another checkpoint is that the AI model can handle 10,000 checks at the same time, while still maintaining the desired output speed and accuracy.

**Stakeholders (interested parties, who, when, how they’re affected): **
The three main stakeholders will be the general public, social media companies, and the communities living near AI data centers. First, the general public of all ages are affected by the speed of information exposure from AI-generated videos. This is especially true if they are heavy users of video-based platforms like Tiktok or Youtube. High-risk groups include teens and young adults (ages 13–25) and older adults (60+), who consume large volumes of video content and have varying levels of digital literacy. As a result, fast and accurate deepfake detection is essential to limit exposure to misinformation and reduce its spread.
	
Second, the social media companies, the biggest paying customers of AuthenticVision. Their platforms need timely and accurate deepfake detection to maintain user trust. They rely on AuthenticVision the most during important events such as breaking news, elections, and natural disasters. Slow or inaccurate detection can lead to widespread misinformation, reputation damage, loss of user trust, and potential legal consequences.

Lastly, the communities living near AuthenticVision’s AI data centers. High performing AI models have a high energy consumption rate, which increases the local electricity and water bills. The noise pollution and carbon emission from these facilities will also harm nearby communities. This can worsen the locals’ health, sleep quality, and overall quality of life. In short, the AI data centers that make up AuthenticVision’s infrastructure have serious financial and health implications.
(Source: “Is it safe to live near a data center?” By CLRN team / July 2, 2025 : https://www.clrn.org/is-it-safe-to-live-near-a-data-center/ )

**Customer base’s demographics (including factors such as income, race, gender, interests):**
The demographics most affected by AuthenticVision’s deepfake detection product is the low digital literacy users, who consist of new Internet users, not tech savvy people, and older adults. Whether it is from the user’s naivete or lack of technical experience, these users are more likely to trust AuthenticVision’s automated analysis output as truth. They are also interested in this deepfake detection product because it simplifies their decision-making. In short, using AuthenticVision saves low digital literacy users time.

The second affected customer base’s demographics is the high risk information users. For users such as the voters and the crisis-affected populations, they often make decisions under time-sensitive events like elections and emergencies. In such situations, these users are more likely to trust AI-generated analysis without double-checking it. The high risk information users' reliance on timely analysis makes AuthenticVision’s speed and accuracy important to them.

Users with diverse income and education levels are interested in this product. Due to having limited resources for verifying information, individuals with lower income or education may rely on AuthenticVision’s speed. On the other hand, highly educated users, like journalists and researchers, depend on accuracy for their professional work. For people with high income, such as politicians, journalists, and influencers, they rely on accurate information to avoid reputation and financial loss. These high-income users also expect high-quality service.

**Organization or governments that are stakeholders:**
The main organizations interested in this product’s detection speed are social media companies (Facebook, Twitter, etc.) which rely on fast detection to build user trust and protect those users against harmful AI-generated content, and the Environmental Protection Agency (EPA), which is concerned with the environmental impact of the data centers supporting AI technology.

**The relationship between the three main stakeholders:**
The relationship between the three main stakeholders is give and take. The general public consumes content provided by social media platforms, which lets companies generate profit through user engagement and data collection. However, the relationship between these stakeholders with the communities near data centers is more complex. While social media users and companies benefit from high-performance technology, local communities bear the environmental and economic costs of hosting the physical infrastructure. Some of such costs is the increased energy and water use, noise, and carbon emissions that worsen the quality of life. At the same time, these communities may have more job opportunities related to data center construction and operations.

### 1.C.2.2 OKR 2 Metric(s) with Experiment(s)

For product speed, the chosen metrics are the analysis speed (the time it takes for AI to process the uploaded video and generate analysis output) and overall accuracy (the product’s ability to correctly classify content as real or AI-generated). The experiment below will measure both of these metrics for single video check and when checking on 10,000 videos at the same time.

- Step 1: Collect 10,000 videos, with 50% being AI-generated and the other 50% genuine content from sources such as Youtube and social media. The AI-generated content is from Youtube channels that correctly label their content as from AI, and from AI models such as ChatGPT, Clauded, and Gemini. The real content is from videos produced before 2015, which are more likely to be real due to AI technology that was not as advanced at that time. AI experts will be involved in the data collection process to ensure videos are labelled correctly.
- Step 2: Upload all 10,000 videos on AuthenticVision’s website at the same time to obtain analysis results.
- Step 3: For each video, measure the analysis time (in seconds), the confidence score (in %), and the analysis correctness (yes/no)
- Step 4: Calculate the average speed from The sum of analysis speed of each video  / 10,000 videos
- Step 5: Calculate the overall accuracy from Correct predictions / 10,000 videos
- Step 6: The product accuracy OKR is a success when both the analysis speed per video and the average analysis speed is equal or less than 3 seconds, and overall accuracy is at 95% or higher. If any of these metrics are lower than expected, keep training the AI models until it outputs these desired metrics.

### 1.C.2.3 OKR 2 Ethical Impact(s)/Issues(s)

Ethical impact #1: When strong AI performance harms the environment

Source of actual case of AI harming the env: https://sustainabilitydialogue.uchicago.edu/news/data-centers-pollution-and-the-communities-left-behind/

Scenario: In a global record high heat wave, AuthenticVision handles over 10,000 video checks at the same time. To maintain the desired speed and accuracy metrics, the AI model increases GPU usage. Combined with this company’s infrastructure having a hard time cooling the system, this causes a higher energy consumption and environmental harm.

<p dir="ltr" style="line-height:2.4;margin-top:0pt;margin-bottom:0pt;" id="docs-internal-guid-ed8e8d89-7fff-bac5-8fea-fb8c91e8a113"><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Ethical Impact Risk Table</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Stakeholder | Financial Risk | Privacy Risk | Conflicting Interest Risk | Violation of Rights
-- | -- | -- | -- | --
User | Mid | Low | Mid | High
Company | High | Low | Mid | Mid
Community | High | Low | High | High

</div>

Analysis of Ethical Impact Risk: 
1. General social media user: 
The financial risk for the general users is medium, because the financial loss depends on how close they live near the AI data centers. The closer they are, the higher their electrical and water bills are.
Their privacy risk is also low as privacy risk does not relate to environmental impact. 
However, the risk of conflicting interest is medium. While the general users want high AI performance such as accurate deepfake detection, communities near data centers want to lessen environmental impact.
This leads to the medium risk of violation of rights. The general users are harmed by climate change impacts such as more heatwaves, droughts, stronger hurricanes, and the increasing global temperature (Source: NASA: https://science.nasa.gov/climate-change/effects/)

2. Social media companies: 
The financial risk for social media companies is high, because climate changes’ effects such as hurricanes and droughts means these companies need more money to spend on obtaining energy resources like water and electricity. More natural disasters make it more likely that their facilities and data centers will be damaged, which costs money to maintain and fix their infrastructure.
Privacy risk is low, because similar to social media users, privacy risk does not relate to the environmental impact.
The risk of conflicting interest is medium. Social media companies want the high performance that AI brings, but they need to balance it with their infrastructure cost and potential legal consequences from local communities if their data centers harm the environment too much. In February 2026, EdgeCore’s data center at Monterey Park was forced to halt construction due to local communities’ protest. (Source: https://sustainabilitydialogue.uchicago.edu/news/data-centers-pollution-and-the-communities-left-behind/
The risk of violation of rights is high, because data centers are proven to harm the environment, which can lead to social media companies landing in legal consequences for causing water, air, and noise pollution. From the Mississippi locals, Amazon got filed a class-action lawsuit in February 2026 for Clean Water Act violations due to their data center for draining significant water from the Big Black River, and for causing air pollution that increased the local’s childhood asthma rates (Source: https://sustainabilitydialogue.uchicago.edu/news/data-centers-pollution-and-the-communities-left-behind/

3. Communities near data centers: 
The financial risk for this stakeholder is high, because of the increased water and electricity bills. The air, water, and noise pollution will also impact their health, which increases the local’s medical cost. 
Privacy risk is low, because similar to social media users, privacy risk does not relate to the environmental impact.
The risk of conflicting interest is high. Social media companies want the high performance that AI brings, but they need to balance it with the infrastructure cost and potential legal consequences from local communities if their data centers harm the environment too much. In February 2026, EdgeCore’s data center at Monterey Park was forced to halt construction due to local communities’ protest. (Source: https://sustainabilitydialogue.uchicago.edu/news/data-centers-pollution-and-the-communities-left-behind/
The risk of violation of rights is high, because data centers can harm the environment, which can lead to social media companies suffering from legal consequences for causing water and air pollution. In February 2026, the Mississippi locals filed a class-action lawsuit against Amazon for Clean Water Act violations. This is because Amazon’s data center drained significant water from the Big Black River, and caused air pollution that increased the local’s childhood asthma rates (Source: https://sustainabilitydialogue.uchicago.edu/news/data-centers-pollution-and-the-communities-left-behind/

### 1.C.2.4 OKR 2 Ethical Safeguards

AuthenticVision can decrease environmental impact by optimizing data center cooling systems, airflow management, and server efficiency to minimize unnecessary energy waste. According to Energy Star website, professionals such as HVAC technicians, environmental engineers, and data center architects can work together to implement these energy-saving measures. For example, HVAC technicians and data center architects can collaborate to install more efficient energy cooling systems in data centers.  

How to measure effectiveness
Power Usage Effectiveness (PUE)
Energy consumption (kWh)
Cooling energy reduction %
Example: PUE reduced from 2.3 → 1.49 (34% improvement)

Real companies using this safeguard
Google
Uses optimized airflow and cooling systems
Achieved industry-leading efficiency (case study referenced by ENERGY STAR)



