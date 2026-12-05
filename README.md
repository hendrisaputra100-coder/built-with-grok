# Built with Grok

Live websites and business apps from my work at [Jarvis Developer](https://www.jarvisdeveloper.web.id) and [Dumai Send](https://www.dumaisend.com).

I use Grok Bot agents to deploy, update, and operate this work in production — for example, shipping the Jarvis site on Cloudflare Workers, adding new demo pages, taking QRIS payments live, and maintaining client sites. This repository is a public showcase (screenshots and links only). Application source for client projects is not published here.

[Profile](https://github.com/hendrisaputra100-coder) · [jarvisdeveloper.web.id](https://www.jarvisdeveloper.web.id) · [X @Hsaputra100](https://x.com/Hsaputra100)

## Jarvis Developer

**Live:** [www.jarvisdeveloper.web.id](https://www.jarvisdeveloper.web.id)

Company website for Jarvis Developer: websites and digital systems that help local businesses introduce themselves online, tidy daily records, and run operations.

**Stack:** Cloudflare Workers with static assets, KV, QRIS payments.

**With Grok Bot:** The site is deployed and maintained with Grok Bot agents on Cloudflare Workers. New pages and demos are shipped the same way.

![Jarvis Developer desktop](screenshots/jarvis-developer-desktop.jpg)
![Jarvis Developer mobile](screenshots/jarvis-developer-mobile.jpg)

## QRIS checkout

**Live:** [www.jarvisdeveloper.web.id/bayar/?paket=compro-basic](https://www.jarvisdeveloper.web.id/bayar/?paket=compro-basic)

Checkout for Jarvis website packages and monthly service. Customers scan a QRIS code that already carries the package amount (generated per package from a static QRIS, with the EMV CRC recomputed), pay with an e-wallet or m-banking app, then send proof of payment over WhatsApp. Payments are checked manually. The QR is hidden in the screenshots.

**Stack:** Cloudflare Workers, KV, QRIS payments.

**With Grok Bot:** Built on the Jarvis site and taken live with Grok Bot agents after a test period.

![QRIS checkout desktop](screenshots/qris-checkout-desktop.jpg)
![QRIS checkout mobile](screenshots/qris-checkout-mobile.jpg)

## Kholid Archery Academy (KHA)

**Live:** [kholidarchery.web.id](https://kholidarchery.web.id)

Client web app for Kholid Archery Academy, an archery academy. The public site covers the program and trial registration; the app also includes member login.

**Stack:** React frontend, FastAPI backend, MongoDB, Cloudflare Pages (frontend).

**With Grok Bot:** Deployed and further developed with Grok Bot agents. The application source stays private.

![Kholid Archery Academy desktop](screenshots/kha-desktop.jpg)
![Kholid Archery Academy mobile](screenshots/kha-mobile.jpg)

## Dumai Send

**Live:** [www.dumaisend.com](https://www.dumaisend.com)

Operations site for Dumai Send, a local courier service in Dumai — pickup and delivery for packages, documents, food, and errands.

**With Grok Bot:** The live site is maintained and updated with Grok Bot agents. A related public repo, [resi-dmisend](https://github.com/hendrisaputra100-coder/resi-dmisend), holds the digital receipt (resi) page used with this service.

![Dumai Send desktop](screenshots/dumai-send-desktop.jpg)
![Dumai Send mobile](screenshots/dumai-send-mobile.jpg)

## PDSI — PT Pelayaran Dumai Samudra Indah

**Live:** [pdsidumai.com](https://pdsidumai.com)

Company site for a ship agency in Dumai, Riau. It presents port-agency services for ship owners and operators, in Indonesian and English.

**With Grok Bot:** A live client website delivered through Jarvis Developer and maintained with Grok Bot agents.

![PDSI desktop](screenshots/pdsi-desktop.jpg)
![PDSI mobile](screenshots/pdsi-mobile.jpg)

## Needs-analysis questionnaire

**Live:** [kuesioner.jarvisdeveloper.web.id](https://kuesioner.jarvisdeveloper.web.id)

Web questionnaire used by Jarvis Developer to gather requirements for a Dinas Perhubungan (transportation department) web application.

**With Grok Bot:** Hosted on a Jarvis Developer subdomain and maintained with Grok Bot agents.

![Questionnaire desktop](screenshots/kuesioner-desktop.jpg)
![Questionnaire mobile](screenshots/kuesioner-mobile.jpg)

## Example sites

These are fictional example businesses, hosted on the Jarvis site, to show the kind of website Jarvis Developer delivers. Each page is marked as a demo.

They run as static sites under the Jarvis Cloudflare Workers deployment. Grok Bot agents deploy and update them there. The Honda Arista car-sales demo was added and taken live with Grok Bot.

### Car sales — Honda Arista

**Live:** [www.jarvisdeveloper.web.id/contoh/sales-mobil/](https://www.jarvisdeveloper.web.id/contoh/sales-mobil/)

Example personal-sales site: browse models, run a credit simulation, and plan a test drive.

![Car sales desktop](screenshots/sales-mobil-desktop.jpg)
![Car sales mobile](screenshots/sales-mobil-mobile.jpg)

### Workshop — Bengkel Maju Motor Dumai

**Live:** [www.jarvisdeveloper.web.id/contoh/bengkel/](https://www.jarvisdeveloper.web.id/contoh/bengkel/)

Example motorcycle and car workshop site for Dumai, with services and clear pricing.

![Workshop desktop](screenshots/bengkel-desktop.jpg)
![Workshop mobile](screenshots/bengkel-mobile.jpg)

### Water depot — Depot Air Segar Murni

**Live:** [www.jarvisdeveloper.web.id/contoh/depot-air/](https://www.jarvisdeveloper.web.id/contoh/depot-air/)

Example refill drinking-water depot site, with delivery in the Dumai area.

![Water depot desktop](screenshots/depot-air-desktop.jpg)
![Water depot mobile](screenshots/depot-air-mobile.jpg)

### Salon — Salon Ayu Cantik

**Live:** [www.jarvisdeveloper.web.id/contoh/salon/](https://www.jarvisdeveloper.web.id/contoh/salon/)

Example beauty salon site, with services and WhatsApp booking.

![Salon desktop](screenshots/salon-desktop.jpg)
![Salon mobile](screenshots/salon-mobile.jpg)

## Open source

**Repo:** [qris-dinamis](https://github.com/hendrisaputra100-coder/qris-dinamis)

A small MIT-licensed JavaScript library that takes a static QRIS (EMVCo) payload, embeds an exact rupiah amount, and recomputes the CRC so e-wallet and m-banking apps will accept the QR. It includes a browser demo that runs entirely on the client. The same approach is used on the [QRIS checkout](https://www.jarvisdeveloper.web.id/bayar/?paket=compro-basic) above. The repository uses a fictional sample payload and does not include a live merchant QR or account data.

## Stack used across this work

Cloudflare Workers and Pages, D1 / KV, React, FastAPI, MongoDB, QRIS payments.

## Contact

- Website: [www.jarvisdeveloper.web.id](https://www.jarvisdeveloper.web.id)
- X: [@Hsaputra100](https://x.com/Hsaputra100)
