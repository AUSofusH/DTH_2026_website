# Scams, AI, and Security 

## What is the Scam?  

Recently, an organized criminal network of scammers was targeted by law enforcement, leading to nine arrests. According to Tjekdet (2026b), the nine are charged with defrauding 300 Danes to the tune of 10 million Danish kroner, with additional fraud attempts totaling 220 million kroner. The scammers used phishing emails and text messages to entrap their victims, coupled with phone calls with a spoofed caller ID to mask the real phone number. 

The emails are constructed to appear virtually identical to emails from the real service providers. The only tell is that the sender has a strange or unrelated email address. After the victim clicks the phishing link, they're taken to a login portal that prompts them to enter their credentials and bank account number. Using the extracted information, a scammer calls the victim to inform the them that they are being scammed, and through another fake online banking or MitID interface, the victim scans a QR code with their phone, which unknowingly authenticates the scammer's login request. The scammer can then begin requesting money transfers, while instructing the victim to confirm them, under the pretense that these requests are to return the fictitious transfers the scammer called to warn about (Bjørnager et al., 2026a). 

 The sophistication here lies in the scammers' ability to get between the victim and MitID by hijacking their authentication request with their own look-alike login portal and sending that access key to the scammer, who is already in possession of the victim's username (Bjørnager et al., 2026a). 

## Who and what is involved? 

The parties involved are a domestic group of scammers targeting exclusively Danish citizens who are dependent on MitID's infrastructure to access their online banking services. However, the scammers have managed to gain access to MitID themselves, exploiting the initial two-factor QR code verification. The victims use their own email provider and their own MitID app. The scammers consolidated their various tools onto a platform they created called "SecretVoIP", which helps speed up their workflows and simplifies otherwise technical tasks (Bjørnager et al., 2026b). While the scammers require the trust and coorporation of their victims for much of the process, the scammers do personally access the online banking service of the victims, and they also interact with MitID's login system on their end. 

The scammer and the victim are initially connected by the phishing emails, and they need to be accessed and interacted with in good faith by the victim. After the information is entered, it is stored and handed over to one of the scammers in the operation, allowing them to use the credentials to get to the final stage of the scam after making contact via phone call.  

## What does AI change? 

While several of the crucial steps require a human in the loop and the first step makes use of relatively simple email botnets to mass-send phishing emails, the steps that require a scammer to actively interact with the victims have been streamlined. SecretVoIP simplifies and organizes the tasks the scammers need to execute, which enables someone who is not necessarily familiar with the technical side of the scam to carry out the entire process on their own (Bjørnager et al., 2026b). Before, a scammer needed to be both smooth-talking in Danish and tech-savvy. Now all they need is an authoritative voice and basic computer skills. 

Tjekdet reports that SecretVoIP was at least partially developed using AI, with the vibe-coding platform "Lovable" and AI coding site "YouWare" credited as a co-author of the platform and a software testbed, respectively (Bjørnager et al., 2026b). While the scam itself is carried out without AI, both the infrastructure that simplifies it and possibly the QR code hijacking technique, were made with AI without formal coding knowledge (Bjørnager et al., 2026b). 

## How could we stop it, and what else would change? 

Scams like this rely on trust in authority, poor IT literacy, and invoking a sense of urgency in the victim. If MitID sends a message, people are likely to follow the given instructions. While many people know to check the sender's address, convincing phishing emails can still deceive recipients who do not inspect it thoroughly. When the scammer makes the call, the victim should phone their bank themselves to verify, they should check the account to verify the scammer's claim of money having been withdrawn, and they must read the details of the fraudulent transfer requests before verifying them.  

Another way to solve the problem could be to utilize AI to scan the contents of emails from unknown senders and compare the content with the sender's address with a directory of known service providers. For instance, an email address pointing to a Bahamian real estate agency would not be sending emails in Danish about the termination of a TV2 Play account. A tool very similar to what I described already exists online in the form of Phishingbox's "KillPhish" tool (n.d.). 

## References 

Bjørnager, J., Engelund Vistisen, J., & Greneaa Hansen, D. (2026a, December 3). Svindelnetværk har fundet metode til at omgå MitID’s sikkerhed. Tjekdet. https://www.tjekdet.dk/svindel/svindelnetvaerk-har-fundet-metode-til-omgaa-mitids-sikkerhed 

Bjørnager, J., Engelund Vistisen, J., & Greneaa Hansen, D. (2026b, December 9). Edderkoppens avancerede svindelmetoder bygger på AI. Tjekdet. https://www.tjekdet.dk/svindel/edderkoppens-avancerede-svindelmetoder-bygger-paa-ai 

PhishingBox, LLC. (n.d.). Free email analyzer | KillPhishTM AI. PhishingBox. Retrieved December 11, 2026, from https://www.phishingbox.com/email-analyzer 