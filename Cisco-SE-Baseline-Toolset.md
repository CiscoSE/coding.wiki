This is **not** an attempt to get every SE to use the same toolset for their development work.  There is strength in diversity, and we grow by experimentation and evolution of our practices - these are strongly encouraged!  That said, there is also value in consistency and ease of collaboration.  To this end we are putting forth the following recommendations as set of common baseline tools that we feel every SE should have installed and functional on their workstations and be minimally proficient in the use thereof.

# Common Baseline Tools
| Tool | Common Baseline |
|------|-----------------|
| Shell | [bash](#bash) |
| Version Control System | [Git](#git) |
| VCS Collaboration Platform | [GitHub](#github) |
| Scripting Language | [Python](#python) |
| Container Platform | [Docker](#docker) |
| RESTful API Client | [Postman](#postman) |

You are most certainly not limited to using only these tools.  In fact, we encourage you to test, use and prove-out other tools and toolchains.  If there is a tool that would benefit the _entire_ SE population by ensuring that _every_ SE has the tool installed and knows how to use it... Create a [new issue](https://github.com/CiscoSE/coding-practices/issues/new) and recommend its adoption.  Just note that we will challenge you on it 😎, because every addition to this baseline means 6,000+ people have to install it and learn how to use it.

This is just a _minimum baseline_ to enable some consistency and reasonable expectation across the global Cisco SE population.


# Benefits
Imagine that you have created something awesome (probably not hard to do 😄 - you are a Cisco SE), and you want to share your awesome creation with your brothers and sisters in the worldwide SE community.  _There's just one problem:_ they can't run or use your awesome creation because they lack the foundational tools on which your creation depends.  ☹️

Establishing this common baseline enables us to set minimum standards for the toolsets that should be installed on every Cisco SE laptop and a training baseline and expectation for general SE knowledge, which enables you to create things with some level of confidence and understanding as to whether or not your peers will be able to use and leverage your creation.

**?:** Writing a Python script that is intended to be ran in or from a bash shell?<br>
**A:** You should be good.  ✅

**?:** Writing something in Ruby, PHP or some other language?<br>
**A:** _That's cool!_  Better create a Docker container for that one.  ✅


**?:** Using some other toolchain that is somehow incompatible with the above baseline?<br>
**A:** You are certainly still free to do so, just know that your creation might not gain widespread use as people would have to learn new tools to use your creation.

# Justification

## bash
Ubiquity.

> "First released in 1989, it has been distributed widely as the default login shell for most Linux distributions and Apple's macOS (formerly OS X). A version is also available for Windows 10." [Bash (Unix shell) - Wikipedia](https://en.wikipedia.org/wiki/Bash_(Unix_shell))

## Git
Ubiquity and alignment with our selection of a VCS Collaboration platform.

## GitHub
This is one were there were certainly several options but after weighing the pros and cons both external and internal, we have settled upon (for now) using both GitHub Enterprise and github.com for our code collaboration and sharing needs.

**Some of the key deciding factors:**
* External adoption and increased visibility of Cisco SE creations (by having them hosted on github.com)
* Internal alignment (GitHub Enterprise)
* Rich collaboration features available for collaborating on a project

## Python
Go ahead and break your bottles, and we'll get this bar fight started!

There is certainly no shortage of programming languages that we could have selected for the Cisco SE baseline.  For example, if you are "developing for the web" JavaScript is by far the strongest and most prevalently used language for that purpose.  The problem is: that isn't our only purpose.  There are many other languages with strengths in various domains and uses, but we cannot ask 6,000+ people to learn 2, 3 or 5 languages because, at our core, we are systems engineers and not professional software developers.  _Heck!  We struggle trying to get some of our peers to learn the basics of **one** language._

Why Python?  Because of its **broad applicability to our Systems Engineering domain** - both now and in the future.  We can use it to perform engineering calculations, work with our products' APIs, and create: automations, APIs and services that run on a variety of our platforms including running natively on many of our routing and switching platforms.  Additionally, Python's robust and diverse development community means that we can leverage (and contribute to) the volumes of community developed and supported packages and libraries that are suitable not only for traditional Systems Engineering tasks but also new advances in machine learning, data analytics and etc.

Again, inclusion of Python in this Cisco SE baseline, doesn't mean that you must develop exclusively in Python.  You may use whatever language you choose.  However, we will set a minimum expectation that Cisco SEs know basic Python syntax and can run and leverage tools and demos created by another Cisco SE - in the Python language.  _It is our minimum baseline._

## Docker
Ease of Use.  Cross-platform availability.  Industry alignment.

We are including a container platform in the baseline to make the baseline more robust and complete.  It isn't reasonable to assume that everyone's laptop will have all of the dependencies and environment configurations that are needed to use your creation.  Containers help us solve this problem and extend the breadth of creations that can be created and reused without all from a single and (hopefully) simple baseline toolset.

Why Docker?  Because of its broad use in the DevOps community, and its relative ease of use on both (SE) developer workstations and in production datacenters and cloud services.  Docker containers allow Cisco SEs to share the customized environments that their creations need by including the full build-specs (Dockerfile) for that environment right within their source code.

## Postman
If you are going to work with APIs, you need an API client.  How else are you going to know if the issue you are experiencing is in your code or simply something not working as expected with the API in question?

Why Postman?  Because it's what most of us are using.  Yes, there are others out there.  Yes, they are all doing pretty much the same thing.  Yes, we understand that the _(insert your favorite API client here)_ has some awesome feature(s) that you really like (Postman has many as well).  This decision is one where we aren't saying that we are picking the "best" or "most robust" or "etc...", we are saying that this one is being used by the most people, and adding this to the baseline will enable us to train and share and generally work better together.

Feel free to use what you want, but I hope you have a copy of Postman on your machine because you'll run into instructions telling you do things where you will need it, and people will try to share Postman collections with you.  #ChooseYourBattles  😎
