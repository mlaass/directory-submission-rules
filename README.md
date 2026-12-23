# Directory submission rules

What 114 launch, SaaS, AI-tool and software-download directories say **in their own terms** about who may submit a
product, automated access and accurate listings. Each row has the quoted sentence, a link to the page it is from and the
date it was read (2026-12-05 to 2026-12-19).

Use it before you hand a launch list to a VA, an AI browser agent or a submission service: some directories ban automated
or third-party submissions and remove listings that break the rule; most say nothing about who submits.

- **Data:** [`directories.csv`](directories.csv) (one row per directory, UTF-8).
- **Signals** are keywords found in the quote, not a legal reading: `automated` (5), `third-party`
  (2), `maker/owner` (6), `authorised` (3), `accurate info`
  (23). Read the quote and the linked page before you rely on a row.
- **sign_in** is how the submit form asks you to log in (`none`, `email`, `google`, `github`, `?` = not recorded).
  **dofollow** is whether the listing link was dofollow when checked (`?` = unknown).

Terms change. The linked page is the authority; open an issue or PR when a quote is out of date.

## How to check a directory yourself

Open its terms (usually in the footer) and the submit page, and search for:

- "automated", "bots", "non-human": a ban on automated access usually covers form-filling scripts and AI agents.
- "on behalf of", "third parties", "agents": some sites name submission services directly.
- "maker", "own or represent", "authorised": tells you whether a helper may submit for you.

A longer write-up with the four groups (no third-party submissions / maker only / owner or someone authorised / silent) is
on [plainlisted.netlify.app](https://plainlisted.netlify.app/directory-submission-rules.html?utm_source=github-own&utm_medium=content&utm_campaign=017-directory-submissions).

## The table

| Directory | Type | Sign-in | Dofollow | Signals | What the rules say |
|---|---|---|---|---|---|
| [About.me](https://about.me) | profile | google | no | accurate info | "You promise to provide us with accurate, complete, and updated registration information about yourself." ([source](https://about.me/legal/terms)) |
| [AgenticSkills](https://agenticskills.io) | other | ? | ? | – | "a skill needs a published SKILL.md, a reachable source repo, a discernible scope" ([source](https://agenticskills.io/methodology)) |
| [AI Tool Mall](https://www.aitoolmall.com) | AI tools | ? | ? | automated | "You agree not to access (or attempt to access) the service through automated means" ([source](https://aitoolmall.com/terms-of-service/)) |
| [Altern](https://altern.ai) | AI tools | google | ? | maker/owner | "We list AIs submitted by their makers and curated by our team." ([source](https://altern.ai/terms)) |
| [Alternative.me](https://alternative.me) | alternatives | ? | no | – | "You are solely responsible for the content you are putting on Alternative.me." ([source](https://alternative.me/terms/)) |
| [AlternativeTo](https://alternativeto.net) | alternatives | email | no | – | "post spam, advertising or affiliate links disguised as recommendations" ([source](https://alternativeto.net/about/terms/)) |
| [API Tracker (Apideck)](https://apitracker.io/) | other | none | ? | – | "Basic listings and factual updates are free." ([source](https://apitracker.io/submit)) |
| [APIs.guru OpenAPI Directory](https://apis.guru/) | other | none | ? | maker/owner | "Anyone can add or change an API, not only API owners." ([source](https://github.com/APIs-guru/openapi-directory/blob/main/README.md)) |
| [appimage.github.io (AppImageHub catalog)](https://github.com) | software downloads | github | yes | – | "The pull request must add (or change) exactly this one file in data/" ([source](https://github.com/AppImage/appimage.github.io/blob/master/README.md)) |
| [AppImageHub (pling)](https://www.appimagehub.com) | software downloads | email | yes | maker/owner | "the Makers give their assurance that they are entitled to use and disseminate the contents" ([source](https://www.opendesktop.org/terms/general)) |
| [Appvizer](https://www.appvizer.com) | software reviews | ? | yes | – | "Use duplicate textual content, including that of your website." ([source](https://www.appvizer.com/about/terms-of-service)) |
| [BAI.tools](https://bai.tools) | AI tools | google | ? | – | "Submit without backlink for free!" ([source](https://bai.tools/submit-ai-tools)) |
| [BetaList](https://betalist.com) | launch | ? | yes | – | "We do not accept app store links or pages hosted on free subdomains." ([source](https://betalist.com/terms/submissions)) |
| [Build Voyage](https://buildvoyage.com) | launch | none | yes | automated; third-party | "automated agents acting for someone else, and we may decline or remove listings" ([source](https://buildvoyage.com/terms)) |
| [Business-Software.com](https://www.business-software.com) | software reviews | ? | yes | – | "you acknowledge that the information you provide is true to the best of your knowledge" ([source](https://www.business-software.com/add-your-product/)) |
| [Capterra / GetApp](https://www.capterra.com) | software reviews | google | yes | accurate info | "Product, vendor, and review information must be truthful and verifiable." ([source](https://legal.g2.com/community-guidelines)) |
| [ComparaSoftware](https://www.comparasoftware.com) | software reviews | ? | no | – | "Ganamos dinero a través de los proveedores que publican sus productos en nuestra plataforma." ([source](https://www.comparasoftware.com/)) |
| [Crozdesk (Revleads)](https://crozdesk.com) | software reviews | email | yes | accurate info | "Vendor hereby confirms that all Vendor Content provided is accurate, complete, up-to-date" ([source](https://revleads.com/terms)) |
| [Crunchbase](https://www.crunchbase.com) | profile | ? | no | – | "You are responsible for all Content you contribute, in any manner, to the Service" ([source](https://about.crunchbase.com/terms-of-service/)) |
| [CtrlAlt](https://ctrlalt.cc) | launch | email | yes | automated | "you will not access the Site through automated or non-human means" ([source](https://ctrlalt.cc/terms)) |
| [Dang.ai](https://dang.ai) | AI tools | ? | yes | maker/owner | "Listing content, trademarks and outbound links remain the responsibility of their respective owners." ([source](https://dang.ai/terms)) |
| [Dark Mode Design](https://www.darkmodedesign.com) | showcase | ? | yes | – | "All sites handpicked and curated by Cai Cardenas." ([source](https://www.darkmodedesign.com/about)) |
| [Dealroom](https://dealroom.co) | profile | ? | no | – | "The data shown to you is for your personal and/or internal business purposes only." ([source](https://dealroom.co/terms-of-service)) |
| [DevHunt](https://devhunt.org/) | dev | google | yes | – | "Tools for developers: open-source projects, APIs and SDKs, frameworks and libraries" ([source](https://devhunt.org/faq)) |
| [DiscoverCloud](https://www.discovercloud.com) | software reviews | ? | yes | – | "Refuse, move, or remove any content that you submit to our Sites for any reason." ([source](https://www.discovercloud.com/terms-of-use)) |
| [Does It ARM](https://github.com) | software downloads | github | yes | – | "Apps are manually reported here" ([source](https://github.com/ThatGuySam/doesitarm/blob/master/README.md)) |
| [Dofollow.Tools](https://dofollow.tools) | AI tools | ? | yes | accurate info | "Provide accurate and truthful information about your tool" ([source](https://dofollow.tools/terms-of-service)) |
| [Download3K](https://www.download3k.com) | software downloads | none | yes | third-party; authorised | "We accept software submitted by Developers or their authorized agents." ([source](https://www.download3k.com/submit.php)) |
| [Efficient App](https://efficient.app) | launch | ? | yes | accurate info | "any information you provide to us is truthful, accurate, and complete" ([source](https://efficient.app/terms)) |
| [European Alternatives](https://european-alternatives.eu) | privacy / EU | ? | yes | – | "The Comments will not be used to solicit or promote business or custom" ([source](https://european-alternatives.eu/terms)) |
| [F6S](https://www.f6s.com) | profile | google | no | accurate info | "provide accurate, correct and truthful information" ([source](https://www.f6s.com/terms)) |
| [Fazier](https://fazier.com) | launch | ? | yes | – | "A backlink to our site is required (on your homepage or footer)" ([source](https://fazier.com/submit)) |
| [Feedough](https://www.feedough.com) | launch | ? | yes | – | "Submitting is free, and no one pays to be listed." ([source](https://www.feedough.com/submit-your-startup/)) |
| [FileHorse](https://www.filehorse.com) | software downloads | ? | no | maker/owner | "must clearly identify the owner of the software or application" ([source](https://www.filehorse.com/software-policy/)) |
| [Filepuma](https://www.filepuma.com) | software downloads | ? | no | – | "Filepuma retains the right to reject or delist any product, even if already listed" ([source](https://www.filepuma.com/submit_program/)) |
| [FinancesOnline](https://financesonline.com) | software reviews | ? | yes | – | "You may not submit any content that you are not entitled to share" ([source](https://financesonline.com/terms-of-use/)) |
| [Future Tools](https://www.futuretools.io) | AI tools | ? | no | – | "Submit it below and Matt will review it." ([source](https://www.futuretools.io/submit-a-tool)) |
| [Futurepedia](https://www.futurepedia.io) | AI tools | ? | yes | – | "We accept AI tools only and do not allow NSFW (Not Safe for Work) tools" ([source](https://www.futurepedia.io/terms-of-service)) |
| [G2](https://my.g2.com) | software reviews | google | yes | accurate info | "Product, vendor, and review information must be truthful and verifiable." ([source](https://legal.g2.com/community-guidelines)) |
| [Gartner Peer Insights](https://www.gartner.com) | software reviews | ? | no | – | "the team will assess the product and credentials" ([source](https://www.gartner.com/reviews/listing-guidelines)) |
| [GoEuropean](https://www.goeuropean.org) | privacy / EU | ? | yes | – | "you’re helping others discover and support European businesses" ([source](https://goeuropean.org/submit-an-alternative)) |
| [Good AI Tools](https://goodaitools.com) | AI tools | google | ? | – | "Submitting duplicate listings or creating multiple accounts to circumvent our policies" ([source](https://goodaitools.com/terms)) |
| [GoodFirms](https://www.goodfirms.co) | software reviews | ? | yes | accurate info | "Users are only expected to submit accurate and up-to-date content" ([source](https://www.goodfirms.co/terms-of-use)) |
| [Gravatar](https://gravatar.com) | profile | email | yes | accurate info | "you agree to provide us with complete and accurate information" ([source](https://automattic.com/tos/)) |
| [heise Download](https://www.heise.de) | software downloads | ? | no | – | "Sie haben sicherzustellen, dass Sie die notwendigen Rechte besitzen" ([source](https://www.heise.de/download/page/Nutzungsbedingungen-fuer-Entwickler-heise-Download-3204509)) |
| [Huzzler](https://huzzler.so) | launch | ? | yes | accurate info | "You must provide accurate information when creating an account" ([source](https://huzzler.so/terms)) |
| [Insidr AI](https://www.insidr.ai) | AI tools | none | ? | – | "We review every submission, and add the ones we would recommend" ([source](https://www.insidr.ai/submit-tools/)) |
| [ITQlick](https://www.itqlick.com) | software reviews | ? | no | – | "by submitting any request on the Website, you agree that we may send e-mail" ([source](https://www.itqlick.com/Terms)) |
| [KillerStartups](https://www.killerstartups.com) | launch | ? | yes | – | "The next form will allow you to submit details your startup and your story!" ([source](https://www.killerstartups.com/submit-startup/)) |
| [Lapa Ninja](https://www.lapa.ninja) | showcase | ? | yes | – | "Anyone can submit a website for consideration by emailing hi@lapa.ninja." ([source](https://www.lapa.ninja/policy/)) |
| [LaunchIgniter](https://launchigniter.com) | launch | ? | yes | – | "We may remove products that violate these terms or our community guidelines." ([source](https://launchigniter.com/terms)) |
| [Launching Next](https://www.launchingnext.com) | launch | none | yes | – | "Submitting to Launching Next is free" ([source](https://www.launchingnext.com/submit/)) |
| [LaunchVault](https://www.launchvault.dev) | launch | google | yes | – | "Manipulate voting, rankings, or engagement metrics" ([source](https://www.launchvault.dev/legal/terms)) |
| [LinkedIn company page](https://www.linkedin.com) | profile | ? | no | – | "Do not create a fake profile or falsify information about yourself" ([source](https://www.linkedin.com/legal/professional-community-policies)) |
| [Local-First Web](https://github.com) | privacy / EU | github | yes | – | "Please submit a pull request for any changes." ([source](https://github.com/mylofi/lofi.so/blob/main/README.md)) |
| [Mac Informer](https://macdownload.informer.com) | software downloads | google | no | – | "should not promote gambling, violence, sex, extremism, terrorism" ([source](https://macdownload.informer.com/partners.php)) |
| [MacMenuBar](https://macmenubar.com) | software downloads | none | yes | – | "upload at least 3 high-quality screenshots showing your app in the actual macOS menu bar" ([source](https://macmenubar.com/submit-your-menu-bar-app/)) |
| [MacUpdate](https://www.macupdate.com) | software downloads | google | yes | – | "community-powered platform from which users can find new applications" ([source](https://www.macupdate.com/terms/website)) |
| [magicbox.tools](https://magicbox.tools) | AI tools | ? | yes | maker/owner; accurate info | "Submit accurate information about AI tools you own or represent" ([source](https://magicbox.tools/terms)) |
| [MajorGeeks](https://www.majorgeeks.com) | software downloads | ? | no | – | "may not use the content or trademarks without COMPANY's prior written consent" ([source](https://www.majorgeeks.com/content/page/terms_of_service.html)) |
| [Malavida](https://www.malavida.com) | software downloads | ? | no | – | "Usage must be compatible with the purposes of the website" ([source](https://www.malavida.com/en/legal/)) |
| [NewTools.site](https://newtools.site) | AI tools | ? | yes | – | "Please sign in before submitting your product." ([source](https://newtools.site/submit)) |
| [OMR Reviews](https://omr.com) | software reviews | email | no | – | "are subject to separate arrangements and are not the subject of the following provisions." ([source](https://omr.com/en/reviews/terms-conditions)) |
| [Open Launch](https://open-launch.com) | launch | ? | yes | – | "You're responsible for the content you submit." ([source](https://open-launch.com/legal/terms)) |
| [OpenHunts](https://openhunts.com) | launch | google | yes | – | "Misrepresent yourself or your affiliation with others" ([source](https://openhunts.com/legal/terms)) |
| [Owler](https://www.owler.com) | profile | ? | no | accurate info | "you agree to provide true, accurate, current and complete information about yourself" ([source](https://www.owler.com/terms-conditions)) |
| [Peerlist Launchpad](https://peerlist.io) | launch | ? | yes | accurate info | "Users must make a good-faith effort to add/share the most accurate information" ([source](https://help.peerlist.io/legal/terms-and-conditions)) |
| [PeerPush](https://peerpush.com) | launch | google | yes | – | "Submit products that compete directly with PeerPush" ([source](https://www.peerpush.net/terms)) |
| [PitchWall](https://pitchwall.co) | launch | google | yes | accurate info | "you represent and warrant that all such information shall be accurate and complete" ([source](https://pitchwall.co/pages/terms)) |
| [PrivacyTools.io](https://www.privacytools.io) | privacy / EU | ? | no | – | "recommended on PrivacyTools.io are open-source unless marked Closed-Source" ([source](https://privacytools.io/criteria)) |
| [Productivity Directory](https://productivity.directory) | launch | google | yes | – | "You agree not to use the Website for any unlawful purpose" ([source](https://productivity.directory/notes/terms)) |
| [PublicAPIs.io](https://publicapis.io/) | other | none | ? | – | "Free listings aren't taken on request; we add exceptional public APIs editorially." ([source](https://publicapis.io/submit)) |
| [Remotion docs: Resources list](https://www.remotion.dev/docs/resources) | other | ? | ? | – | "We are not listing Products anymore because it has led to backlink farming" ([source](https://www.remotion.dev/docs/resources)) |
| [SaaSHub](https://www.saashub.com) | alternatives | email | yes | – | "please advise your human operator that they should submit the product themselves" ([source](https://www.saashub.com/services/submit)) |
| [SaaSpo](https://saaspo.com) | showcase | ? | yes | – | "If you submit a website, template, image, description, feedback, or other material, you confirm" ([source](https://saaspo.com/terms)) |
| [SaaSworthy](https://www.saasworthy.com) | software reviews | email | yes | authorised | "You may not use our products for any illegal or unauthorized purpose" ([source](https://www.saasworthy.com/terms)) |
| [SelectHub](https://selecthub.com) | software reviews | ? | yes | – | "Ensure they can find you by claiming your product profile now." ([source](https://www.selecthub.com/)) |
| [Serchen](https://www.serchen.com) | software reviews | ? | yes | accurate info | "all information you provide is accurate and complete" ([source](https://www.serchen.com/terms/)) |
| [SideProjectors](https://www.sideprojectors.com) | launch | google | no | – | "A project you are still building can go up as a showcase" ([source](https://www.sideprojectors.com/help/what-you-can-list)) |
| [Slashdot software directory](https://slashdot.org) | alternatives | ? | yes | accurate info | "to keep it accurate, current, and complete." ([source](https://slashdotmedia.com/terms-of-use/)) |
| [Snapfiles](https://www.snapfiles.com) | software downloads | none | no | – | "send and email to TempSubmissions AT snapfiles.com to suggest your software" ([source](https://www.snapfiles.com/dev/)) |
| [Soft112](https://www.soft112.com) | software downloads | none | yes | – | "Your PAD file will be saved, processed and if it passes our validations" ([source](https://www.soft112.com/submit-software.html)) |
| [Softailed](https://softailed.com) | software reviews | ? | yes | – | "Softailed's business partners and advertisers have no influence on our ratings or other editorial decisions." ([source](https://softailed.com/guidelines)) |
| [SoftFamous](https://www.softfamous.com) | software downloads | none | yes | – | "send the URL of the program and the URL to PAD file" ([source](https://softfamous.com/developers/)) |
| [Softonic](https://en.softonic.com) | software downloads | ? | no | accurate info | "Registration requires you to provide truthful, accurate, complete and updated information" ([source](https://hello.softonic.com/terms-of-use/)) |
| [Softpedia](https://www.softpedia.com) | software downloads | ? | no | – | "we do not accept applications where any of the code was written by LLMs" ([source](https://www.softpedia.com/user/submit.shtml)) |
| [Software Advice](https://www.softwareadvice.com) | software reviews | ? | yes | accurate info | "Product, vendor, and review information must be truthful and verifiable." ([source](https://legal.g2.com/community-guidelines)) |
| [Software Informer](https://software.informer.com) | software downloads | google | no | – | "your program should not promote gambling, violence, sex, extremism, terrorism" ([source](https://software.informer.com/partners.php)) |
| [SoftwareSuggest](https://www.softwaresuggest.com) | software reviews | ? | yes | – | "we only accept the highest-quality vendors to list their products" ([source](https://www.softwaresuggest.com/vendors/guidelines)) |
| [SoftwareWorld](https://www.softwareworld.co) | software reviews | ? | yes | – | "Publishing a new software or service listing requires a one-time $99 approval fee." ([source](https://www.softwareworld.co/register/)) |
| [SourceForge (business directory)](https://sourceforge.net) | alternatives | ? | yes | – | "Request a business listings page for your software." ([source](https://sourceforge.net/software/vendors/new)) |
| [spotSaaS](https://www.spotsaas.com) | launch | email | yes | – | "your dashboard shows the one-time listing cost before anything is charged" ([source](https://www.spotsaas.com/get-listed)) |
| [Startbase](https://www.startbase.de) | profile | ? | no | – | "Für diese Inhalte sind alleine Sie verantwortlich." ([source](https://www.startbase.de/tos/)) |
| [Startup Fame](https://startupfa.me) | launch | ? | yes | accurate info | "All registration information you submit will be true, accurate, current, and complete" ([source](https://startupfa.me/pages/terms)) |
| [StartupBase](https://startupbase.io) | launch | google | yes | accurate info | "Your content must be lawful, accurate, and must not:" ([source](https://startupbase.io/terms)) |
| [StartupRanking](https://www.startupranking.com) | launch | ? | no | – | "StartupRanking may change or remove any description or keyword that it considers inappropriate" ([source](https://www.startupranking.com/corp/terms-of-service)) |
| [Stepthrough AI Tools Directory](https://ynteractive.com/content/ai-tools) | AI tools | none | yes | third-party | "a contact email; we reply there (a listing service may use its own address)" ([source](https://ynteractive.com/submit.txt)) |
| [Supertools (The Rundown)](https://supertools.therundown.ai) | AI tools | ? | ? | – | "Email support@therundown.ai with your tool's name, URL, category, and a one-sentence description" ([source](https://supertools.therundown.ai/submit)) |
| [switch-to.eu](https://www.switch-to.eu) | privacy / EU | ? | yes | automated | "Not use automated means (bots, scrapers) to access our services" ([source](https://www.switch-to.eu/en/terms)) |
| [TechDirectory](https://techdirectory.io) | software reviews | ? | ? | – | "the sole responsibility of the person from whom such Content originated." ([source](https://techdirectory.io/about/terms)) |
| [TechPluto](https://www.techpluto.com) | launch | none | yes | – | "In the case of startup listing, we require unique information about the startup." ([source](https://www.techpluto.com/submit-a-startup/)) |
| [TechSpot Downloads](https://www.techspot.com) | software downloads | ? | no | – | "No trolling, no spam, no NSFW content, no ads." ([source](https://www.techspot.com/terms/)) |
| [There's An AI For That](https://theresanaiforthat.com) | AI tools | ? | no | – | "All submissions are manually reviewed by our staff." ([source](https://theresanaiforthat.com/launch/)) |
| [Tiny Startups](https://tinystartups.com) | launch | ? | yes | authorised | "You may only submit products that you own or have authorisation to promote." ([source](https://tinystartups.com/terms)) |
| [Today Launches](https://todaylaunches.com) | launch | none | no | – | "Standard launch queue (2-3 months) Badge for top 3 ranking products No-follow backlink" ([source](https://todaylaunches.com/pricing)) |
| [Toolify](https://www.toolify.ai) | AI tools | ? | no | – | "How long does it take to be listed after I pay and submit?" ([source](https://www.toolify.ai/submit)) |
| [Toolpilot](https://www.toolpilot.ai) | AI tools | ? | ? | accurate info | "not responsible if the information on this site is not accurate, complete, or current" ([source](https://www.toolpilot.ai/policies/terms-of-service)) |
| [ToolScout](https://toolscout.ai) | AI tools | google | ? | – | "every listing is reviewed by a human before it goes live" ([source](https://toolscout.ai/submit)) |
| [trusted.de](https://trusted.de) | software reviews | ? | no | – | "erstellen wir gerne gegen eine einmalige Gebühr alle Inhalte" ([source](https://trusted.de/partner)) |
| [Trustpilot](https://business.trustpilot.com) | profile | ? | no | accurate info | "any information you add to your profile is accurate, relevant, and won’t mislead consumers" ([source](https://legal.trustpilot.com/for-businesses/guidelines-for-businesses)) |
| [TrustRadius](https://www.trustradius.com) | software reviews | ? | yes | – | "you agree not to use the Site, Services or the Materials for any commercial purpose" ([source](https://www.trustradius.com/static/terms-of-use)) |
| [Turbo0](https://turbo0.com) | launch | ? | yes | – | "You agree not to engage in any activity that may harm or disrupt the Services" ([source](https://turbo0.com/terms)) |
| [Twelve Tools](https://twelve.tools) | launch | ? | yes | accurate info | "You confirm that the information you provide is accurate and not misleading." ([source](https://twelve.tools/terms)) |
| [Uneed](https://www.uneed.best) | launch | ? | yes | automated | "Engaging in any automated use of the system" ([source](https://www.uneed.best/terms-of-use)) |
| [Wikidata](https://www.wikidata.org) | profile | ? | no | – | "An item is acceptable if and only if it fulfills at least one" ([source](https://www.wikidata.org/wiki/Wikidata:Notability)) |

## About

Collected by [Plainlisted](https://plainlisted.netlify.app/?utm_source=github-own&utm_medium=content&utm_campaign=017-directory-submissions) (Top Focus LLC), a directory-submission service that submits only where a
directory's rules allow it. Data: CC BY 4.0 (quotes remain the directories' own text, quoted for reference). Code: none.
