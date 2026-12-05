
# Web development explained

The internet is a fascinating experience, but people often take it for granted and don't know how it works.

Historically, the internet is a relatively new technology (becoming what it is today starting in the 1990s), but has become so necessary for daily life in most [modern society](success-modern.md) that we have in some ways forgotten what life was like before it.

Like most other aspects of computers, web development encompasses *many* sub-disciplines.

Every single "thing" on the internet is given a sequence of characters as a "uniform resource identifier" (URI) to indicate its location. Sometimes multiple URIs can point to the same thing, and other times a URI is simply routing to multiple other URIs. It's simply a means of specifying a location for the computer.

Most network [protocols](cs-standards.md) work over the internet. Since it's a worldwide network, various protocols and standards need to talk with each other, and their interoperability can be an *extremely* complicated endeavor.

1. HTML was invented in 1990 to send text over the internet.
2. CSS was created in 1994 to fix HTML's shortcomings.
3. JavaScript was made in 1995 to fix the shortcomings of HTML and CSS.
4. jQuery is a JavaScript library made in 2006 to make JavaScript easier to work with HTML and CSS.
5. AngularJS was an attempt in 2010 to fix jQuery.
6. React was made in 2013 to fix AngularJS.
7. Vue was made in 2014 to fix React and Angular.
8. Others like Svelte, Solid, and HTMX were made to fix React onward.
9. About 75% of the websites still run on jQuery.

To add to the above complexity, there are also [cybersecurity](cs-infosec.md) concerns from literally the entire planet. Every website essentially needs a [signed certificate](cs-infosec-authentication.md) to be trustworthy. Even then, it's absolutely crucial to develop [healthy web browsing habits](cs-infosec.md).

Further, the [data language](database.md) has gone through several iterations:

- XML supplements HTML for storing, transmitting and reconstructing data.
- [JSON](cs-langs-specific-js.md), YAML, and S-Expressions have tried to improve on this, though as of right now in the mid-2020s XML and JSON run most of the internet.

## Hardware

The hardware of the internet is a worldwide [network](cs-networks.md), mostly connected through various cables and [wireless signals](engineering-radio.md), along with some [satellite connections](logistics-navigation.md).

While computers maintain constant connection with each other (by human standards), the systems involved require *constant* asynchronous data transfer:

- Sometimes, website data is preloaded to ensure it'll present itself.
- Other times, a resource represents as a placeholder (e.g., an image), and is then replaced by a more memory-consuming resource (e.g., a video).

## Browser and website development

Most of the front-end web development is built in the service of [the web browser](cs-browser.md), but that aspect is directly tied to connecting to the back-end ([API calls](cs-software.md), CSS and JavaScript frameworks, etc.)

## OS

Web servers have layers of configuration:

1. The OS, which is usually Apache [Linux](cs-os-unix.md)
2. HTTP server software
3. [Database](database.md) management software
4. [Code](cs-langs.md)

Many use an "AMP server" configuration (**A**pache HTTP Server, **M**ySQL or **M**ariaDB, and **P**HP or **P**erl or **P**ython). The most popular one by far is Linux (LAMP), though quite a few are Windows-based (WAMP) or macOS (MAMP).

## IP address

Ever since the "Internet of Things", just about every computer has an "IP address". This means they have a code (IPv4 and/or IPv6) to distinguish them from all the other ones.

The "public IP address" is usually the internet-facing "router" or "gateway device" that the computer is connecting through, though it can be a [VPN's IP](cs-infosec.md) if you have one. Underneath that, there are multiple "private IP addresses" assigned to every computer on that network.

There are 3,706,452,992 possible public IPv4 addresses, and IPv6 has some technical hangups. Part of it comes from the fact that IPv4's dotted-quad notation is on the upper threshold of [standard human memorization](mind-memory.md), while IPv6 is absurdly hard to memorize. To that effect, IPv4 addresses have become [somewhat of a tradable commodity](money-economics.md) due to scarcity.

However, IP management has become more complex in light of increased VPN usage. With a VPN, there's another VPN IP to consider as well, meaning that IP blocking isn't necessarily a good solution anymore to deal with people trying to access a website.

## RSS

The RSS and Atom [protocol](cs-standards.md) are utterly simple: an updated ticker-tape of the most recent information available in a feed.

RSS ("really simple syndication") was the inception of the idea, and Atom tried to flesh out the concept further.

RSS and Atom feeds are simple enough that tehy'll probably last as long as the internet. These feeds can apply to nearly anything: blog posts, podcasts, music releases, and just about anything else that can be updated.

Most sites have feeds built-in, but are an often arcane setup to find if you don't know what to look for.

Sometimes, tech companies will *not* make their feeds freely available to enforce [a walled garden](cs-bigtech.md). But, in those instances, you can usually use a third-party update service for whenever a page changes or new content is distributed.

## Always expanding

The internet is constantly changing and adapting, and each technology is constantly adapting to *other* technology improvements. In effect, that means this summarized essay may be mostly obsolete in 10-20 years.
