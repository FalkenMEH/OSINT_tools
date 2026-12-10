# OSINT Resources

A hand-picked list of 93 tools, sites and training resources for open source investigations: geolocation, imagery, video, aircraft and ships, usernames, domains, companies, crypto, archiving, plus a section on Norwegian sources.

Every link was checked in December 2026, and a GitHub Action checks them again every week. Tools that are dead or no longer maintained have been left out.

**Cost:** Free · Free (account) · Freemium · Paid · On request

## Contents

- [Start here: toolkits and directories](#start-here-toolkits-and-directories)
- [Geolocation](#geolocation)
- [Satellite and aerial imagery](#satellite-and-aerial-imagery)
- [Images, video and audio](#images-video-and-audio)
- [Aircraft, ships and vehicles](#aircraft-ships-and-vehicles)
- [Usernames, email and people](#usernames-email-and-people)
- [Domains, websites and infrastructure](#domains-websites-and-infrastructure)
- [Companies, money and sanctions](#companies-money-and-sanctions)
- [Crypto](#crypto)
- [Capture, archiving and analysis](#capture-archiving-and-analysis)
- [Norway](#norway)
- [Practice and challenges](#practice-and-challenges)
- [Learning and methodology](#learning-and-methodology)
- [Use them responsibly](#use-them-responsibly)

## Top 10

If you only bookmark ten:

1. [Bellingcat Online Investigations Toolkit](https://bellingcat.gitbook.io/toolkit): the best reviewed tool directory
2. [GeoHints](https://geohints.com/): learn to recognise countries from poles, bollards and signs
3. [Overpass Turbo](https://overpass-turbo.eu/): find the one place that matches everything in a photo
4. [SunCalc](https://www.suncalc.org/): get the time of day from a shadow
5. [Esri World Imagery Wayback](https://livingatlas.arcgis.com/wayback/): see when something was built or destroyed
6. [InVID WeVerify plugin](https://chromewebstore.google.com/detail/fake-news-debunker-invid/mhccpoafgdgbhnjfhkcmgknndkeenfhe): verify videos and images
7. [WhatsMyName Web](https://whatsmyname.app/): where a username is used
8. [crt.sh](https://crt.sh/): every subdomain that ever had a certificate
9. [ADSB.lol](https://adsb.lol/): unfiltered flight tracking
10. [Wayback Machine](https://web.archive.org/): what a page said before it changed

## Start here: toolkits and directories

Big curated collections. Use them when this list doesn't have what you need.

| Resource | What it's for | Cost |
| --- | --- | --- |
| [Bellingcat Online Investigations Toolkit](https://bellingcat.gitbook.io/toolkit) | Reviewed guides to hundreds of tools, each with cost, difficulty and ethics notes | Free |
| [OSINT Framework](https://osintframework.com/) | Clickable tree of tools sorted by what you start with: a name, an email, an image, a domain | Free |
| [awesome-osint](https://github.com/jivoi/awesome-osint) | One of the largest and most actively updated OSINT lists on GitHub | Free |

## Geolocation

Finding where a photo or video was taken.

| Resource | What it's for | Cost |
| --- | --- | --- |
| [GeoHints](https://geohints.com/) | Visual reference of bollards, utility poles, signs, plates and architecture by country | Free |
| [Plonk It](https://www.plonkit.net/guide) | Country-by-country guides to recognising a place from what you see on the street | Free |
| [GeoGuessr](https://www.geoguessr.com/) | The Street View guessing game that trains geolocation instinct | Paid |
| [Bellingcat OpenStreetMap Search](https://osm-search.bellingcat.com/) | Find places where several features sit close together, such as a church, a bridge and a river | Free |
| [Overpass Turbo](https://overpass-turbo.eu/) | Query OpenStreetMap for any combination of objects and see the results on a map | Free |
| [PeakVisor](https://peakvisor.com/) | Lay a 3D terrain model over a mountain photo to find where the camera stood | Freemium |
| [SunCalc](https://www.suncalc.org/) | Sun direction and shadow length for any place and time, for working out when a photo was taken | Free |
| [Google Earth](https://earth.google.com/) | 3D terrain and buildings, measuring, and (in Earth Pro) historical imagery | Free |
| [Mapillary](https://www.mapillary.com/) | Crowdsourced street-level photos, often where Street View has none | Free |
| [KartaView](https://kartaview.org/) | Another open collection of street-level imagery | Free |

## Satellite and aerial imagery

Seeing what a place looked like, and when it changed.

| Resource | What it's for | Cost |
| --- | --- | --- |
| [Copernicus Browser](https://browser.dataspace.copernicus.eu/) | Sentinel satellite images every few days, worldwide. Successor to Sentinel Hub EO Browser | Free |
| [Esri World Imagery Wayback](https://livingatlas.arcgis.com/wayback/) | Every version of Esri's satellite basemap since 2014, for dating changes | Free |
| [NASA Worldview](https://worldview.earthdata.nasa.gov/) | Daily global imagery, with layers for fires, smoke and snow | Free |

## Images, video and audio

Reverse searching, metadata and checking for manipulation.

| Resource | What it's for | Cost |
| --- | --- | --- |
| [TinEye](https://tineye.com/) | Reverse image search that can sort by oldest match, to find the first appearance | Free |
| [Google Lens](https://lens.google.com/) | Reverse image and object search | Free |
| [Yandex Images](https://yandex.com/images/) | Reverse image search that often finds matches Google misses | Free |
| [Bing Visual Search](https://www.bing.com/visualsearch) | A third reverse image engine worth checking | Free |
| [InVID WeVerify plugin](https://chromewebstore.google.com/detail/fake-news-debunker-invid/mhccpoafgdgbhnjfhkcmgknndkeenfhe) | Browser toolbox: video keyframes, reverse search on many engines at once, forensic filters | Free |
| [Forensically](https://29a.ch/photo-forensics/) | Error level analysis, clone detection, noise analysis and metadata in the browser | Free |
| [FotoForensics](https://fotoforensics.com/) | Error level analysis and metadata, with tutorials | Free |
| [ExifTool](https://exiftool.org/) | The reference tool for reading and writing metadata in images, video and documents | Free |
| [MW YouTube Metadata](https://mattw.io/youtube-metadata/) | Exact upload time, tags and geotag of a YouTube video, playlist or channel | Free |
| [MW YouTube Geofind](https://mattw.io/youtube-geofind/) | Find YouTube videos uploaded with a location near a point | Free |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Download video and audio from many sites to preserve it | Free |
| [Sonic Visualiser](https://www.sonicvisualiser.org/) | Spectrograms and annotation for audio analysis (Doppler, hum, gunshots) | Free |

## Aircraft, ships and vehicles

| Resource | What it's for | Cost |
| --- | --- | --- |
| [ADS-B Exchange](https://globe.adsbexchange.com/) | Flight tracking that does not filter military or private aircraft on request | Free |
| [ADSB.lol](https://adsb.lol/) | Open, unfiltered flight tracking with openly licensed data and free history | Free |
| [adsb.fi](https://adsb.fi/) | Community-run unfiltered flight tracker | Free |
| [OpenSky Network](https://opensky-network.org/) | Non-profit network with open access to flight tracking data | Free (account) |
| [Flightradar24](https://www.flightradar24.com/) | Mainstream flight tracker with good airline data (filters some aircraft) | Freemium |
| [MarineTraffic](https://www.marinetraffic.com/) | AIS ship tracking and vessel details | Freemium |
| [VesselFinder](https://www.vesselfinder.com/) | AIS ship tracking, a second opinion to MarineTraffic | Freemium |
| [OpenRailwayMap](https://www.openrailwaymap.org/) | Railway lines, stations and signalling on a map | Free |
| [Platesmania](https://platesmania.com/) | Photos of number plates and vehicles, grouped by country | Free |

## Usernames, email and people

Use these only with a legal basis and a clear purpose.

| Resource | What it's for | Cost |
| --- | --- | --- |
| [WhatsMyName Web](https://whatsmyname.app/) | Check a username across hundreds of sites in the browser | Free |
| [Sherlock](https://github.com/sherlock-project/sherlock) | Command-line username search | Free |
| [Maigret](https://github.com/soxoj/maigret) | Command-line username search across thousands of sites, with reports | Free |
| [holehe](https://github.com/megadose/holehe) | See which sites an email address is registered on (last updated 2024) | Free |
| [GHunt](https://github.com/mxrch/GHunt) | Investigate a Google account from an email address | Free |
| [Have I Been Pwned](https://haveibeenpwned.com/) | Which data breaches an email address appears in | Free |
| [theHarvester](https://github.com/laramies/theHarvester) | Emails, subdomains and hosts for a domain from public sources | Free |

## Domains, websites and infrastructure

| Resource | What it's for | Cost |
| --- | --- | --- |
| [crt.sh](https://crt.sh/) | Certificate Transparency search: subdomains and certificate history | Free |
| [DNSDumpster](https://dnsdumpster.com/) | DNS records, subdomains and hosts for a domain | Free (account) |
| [urlscan.io](https://urlscan.io/) | Scan a URL safely: screenshot, requests, IPs and related sites | Free |
| [VirusTotal](https://www.virustotal.com/) | Reputation and relations for files, URLs, domains and IPs | Free |
| [Shodan](https://www.shodan.io/) | Search internet-connected devices and services | Freemium |
| [Censys](https://search.censys.io/) | Search hosts and certificates seen on the internet | Freemium |
| [ViewDNS.info](https://viewdns.info/) | Reverse IP, reverse whois, DNS history and more | Free |
| [ICANN Lookup](https://lookup.icann.org/) | Official registration data (RDAP/whois) for a domain | Free |
| [Wayback Machine](https://web.archive.org/) | Archived versions of web pages back to the 1990s | Free |
| [archive.today](https://archive.ph/) | Take a snapshot of a page on demand | Free |

## Companies, money and sanctions

| Resource | What it's for | Cost |
| --- | --- | --- |
| [OpenCorporates](https://opencorporates.com/) | The largest open database of companies worldwide | Freemium |
| [OpenSanctions](https://www.opensanctions.org/) | Sanctions lists, politically exposed persons and wanted lists in one search | Free (non-commercial) |
| [ICIJ Offshore Leaks](https://offshoreleaks.icij.org/) | More than 810,000 offshore entities from the Panama, Paradise and Pandora Papers and other leaks | Free |
| [OCCRP Aleph Pro](https://aleph.occrp.org/) | Hundreds of datasets, registries and leaks for cross-border investigations | On request |
| [GLEIF LEI Search](https://search.gleif.org/) | Legal Entity Identifiers and who owns whom | Free |

## Crypto

| Resource | What it's for | Cost |
| --- | --- | --- |
| [Blockchair](https://blockchair.com/) | Explorer for dozens of blockchains in one place | Free |
| [mempool.space](https://mempool.space/) | Clear Bitcoin explorer for transactions and addresses | Free |
| [Etherscan](https://etherscan.io/) | Ethereum explorer with address labels | Free |
| [Breadcrumbs](https://www.breadcrumbs.app/) | Visual tracing of funds with crowdsourced address attribution | Freemium |

## Capture, archiving and analysis

Preserve what you find before it disappears.

| Resource | What it's for | Cost |
| --- | --- | --- |
| [SingleFile](https://github.com/gildas-lormeau/SingleFile) | Browser extension that saves a complete web page as a single HTML file | Free |
| [ArchiveBox](https://github.com/ArchiveBox/ArchiveBox) | Self-hosted web archive in many formats | Free |
| [Bellingcat Auto Archiver](https://github.com/bellingcat/auto-archiver) | Archive social media posts automatically from a spreadsheet of links | Free |
| [Hunchly](https://www.hunch.ly/) | Captures every page you visit during an investigation, with hashes and notes | Paid |
| [Maltego Graph](https://www.maltego.com/) | Link analysis. The free Basic plan includes the Community Edition for non-commercial use | Freemium |
| [QGIS](https://qgis.org/) | Free GIS for mapping and measuring your findings | Free |

## Norway

Norwegian sources. Many lookups require BankID and are logged, and the person can sometimes see that you searched.

| Resource | What it's for | Cost |
| --- | --- | --- |
| [Norgeskart](https://www.norgeskart.no/) | Kartverket's official map with place names, property boundaries and coordinates | Free |
| [Norge i bilder](https://www.norgeibilder.no/) | Aerial photos of Norway, including historical flights | Free |
| [Høydedata](https://hoydedata.no/) | Laser-scanned terrain and surface models, with a 3D viewer | Free |
| [Vegbilder](https://vegbilder.atlas.vegvesen.no/) | Statens vegvesen's road images of national and county roads, a Norwegian alternative to Street View | Free |
| [Eiendomsregisteret (Kartverket)](https://seeiendom.kartverket.no/) | Property information, and the land register after login | Free |
| [Brønnøysundregistrene](https://www.brreg.no/) | Company register with roles such as board members and owners of sole proprietorships | Free |
| [Proff](https://www.proff.no/) | Company accounts and roles, searchable by person | Freemium |
| [1881](https://www.1881.no/) | Phone directory: name, number and address | Free |
| [Gule Sider](https://www.gulesider.no/) | Phone directory and maps | Free |
| [Statens vegvesen: Finn eier](https://www.vegvesen.no/kjoretoy/kjop-og-salg/kjoretoyopplysninger/finn-eier/) | Who owns a vehicle (login or SMS). Searches are logged | Free |
| [Søk i skattelistene](https://www.skatteetaten.no/person/skatt/skatteoppgjor/sok-i-skattelistene/) | Income, wealth and tax. The person can see that you searched | Free (login) |
| [eInnsyn](https://einnsyn.no/) | Public postal journals from the state and municipalities | Free |
| [Lovdata](https://lovdata.no/) | Laws, regulations and published court decisions | Freemium |
| [Nasjonalbiblioteket](https://www.nb.no/) | Digitised newspapers, books and broadcasts. Much of it needs a Norwegian IP address | Free |
| [Digitalarkivet](https://www.digitalarkivet.no/) | Censuses, church books and other historical records | Free |
| [Seklima](https://seklima.met.no/) | Historical weather observations from Norwegian stations | Free |
| [BarentsWatch](https://www.barentswatch.no/) | Maritime data for Norwegian waters, including AIS | Free |

## Practice and challenges

| Resource | What it's for | Cost |
| --- | --- | --- |
| [Gralhix OSINT exercises](https://gralhix.com/list-of-osint-exercises/) | Free exercises from easy to hard, each with a video walkthrough | Free |
| [Trace Labs Search Party](https://www.tracelabs.org/) | CTF where the flags are real leads on missing persons cases | Free |
| [TryHackMe: OhSINT](https://tryhackme.com/room/ohsint) | Beginner-friendly guided OSINT room | Free (account) |
| [Quiztime](https://gijn.org/stories/the-daily-quiz-that-teaches-journalists-how-to-geolocate-images/) | Daily geolocation quiz community (link is GIJN's introduction to it) | Free |

## Learning and methodology

| Resource | What it's for | Cost |
| --- | --- | --- |
| [Berkeley Protocol](https://humanrights.berkeley.edu/programs-projects/tech-human-rights-program/berkeley-protocol) | International standard for collecting, verifying and preserving digital open source evidence (UN OHCHR) | Free |
| [Bellingcat how-tos](https://www.bellingcat.com/resources/how-tos/) | Step-by-step guides from real investigations | Free |
| [GIJN resources](https://gijn.org/) | Tipsheets and guides from the Global Investigative Journalism Network | Free |

## Use them responsibly

- **Have a reason and a legal basis.** OSINT is research, not a licence to snoop. Know why you are looking and what you are allowed to do with what you find.
- **Look, don't touch.** Don't contact, follow, friend or message the people you research, and don't log in where you aren't allowed.
- **Collect as little as you need**, and store it securely.
- **Preserve and document.** Capture pages with dates and URLs (see [Capture, archiving and analysis](#capture-archiving-and-analysis)), so your findings can be checked.
- **Verify before you conclude.** One source is a lead, not a fact.
- **Mind your own footprint.** Some sites log who searches, and some, like the Norwegian tax lists, show the person who looked them up.

Face recognition search engines are deliberately left out of this list.

## Contributing

Found a dead link or a tool that deserves a place? Open an issue or a pull request with the link and one line on what it does. Free and actively maintained tools are preferred.

## Licence

This list is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The tools themselves belong to their makers and have their own terms.
