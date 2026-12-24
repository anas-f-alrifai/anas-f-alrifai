![Anas Al-Rifai with a network switch, ledger paper and stacks of workshop cups](assets/anas-workbench.png)

# Hi, I’m Anas

Give me a spreadsheet, a router and a question about why the numbers look wrong, and I’m happy to dig in. I build e-commerce projects in PHP and software for Sanad’s staff, finance and IT teams. My favorite part is usually the detail that sounded trivial when we started.

<img src="https://skillicons.dev/icons?i=php" width="38" height="38" alt="PHP"> <img src="https://skillicons.dev/icons?i=js" width="38" height="38" alt="JavaScript"> <img src="https://skillicons.dev/icons?i=ts" width="38" height="38" alt="TypeScript"> <img src="https://skillicons.dev/icons?i=nodejs" width="38" height="38" alt="Node.js"> <img src="https://skillicons.dev/icons?i=express" width="38" height="38" alt="Express"> <img src="https://skillicons.dev/icons?i=vite" width="38" height="38" alt="Vite"> <img src="https://skillicons.dev/icons?i=cloudflare" width="38" height="38" alt="Cloudflare"> <img src="https://skillicons.dev/icons?i=powershell" width="38" height="38" alt="PowerShell">

## The cup that comes in packs of 50

Say you’re planning a workshop. You need 51 cups. The catalog sells them in sleeves of 50. Someone has to remember to order two sleeves, and I’d much rather teach the software that rule once.

That little calculation is part of the **Sanad materials planner**. It takes attendance, days and breaks, works out what to buy, estimates the cost in USD and SYP, and hands the organizer an Excel sheet. Underneath are JavaScript, Cloudflare Workers and D1, with Cloudinary for the catalog photos.

## A few more questions I’ve built around

- **What do we owe this vendor?** In Procurement, purchases and payments feed a vendor ledger. Finance can also issue an Arabic payment-order PDF. Keeping those actions separate means printing an order never changes a balance. I built it with JavaScript, Vite, Cloudflare Workers and D1.
- **What can a colleague still find when the Wi-Fi drops?** The bilingual Staff Portal uses a service worker to keep previously loaded announcements and directory entries searchable offline. The external form can wait for a connection. Finding its name shouldn’t have to.
- **Can the same sign-in feel familiar across two apps?** I tried that with two small Express apps and OpenID Connect, then used Auth0 for Procurement invitations. A colleague follows one setup link and lands in the workspace with the permissions assigned to them.
- **Which device is using the bandwidth?** My MikroTik dashboard uses Node.js and SSH to read RouterOS counters. One reading gives me a number. The difference between two readings tells me something about traffic. There’s an offline demo for exploring the dashboard without a router.
- **What if the total is right and the row count is wrong?** That’s a case my payment-import pilot checks. A TypeScript Excel Office Script reads the report, and the Power Automate pilot checks the batch before writing to SharePoint. Running the same valid batch twice should still leave one copy.

If you’ve ever opened a spreadsheet to answer one small question and ended up building a tool around it, I’d love to hear what the question was. [Find me on LinkedIn](https://linkedin.com/in/anas-f-alrifai)
