<a href="https://portfolio-ebon-tau-66.vercel.app/"><img src="./images/skyline.webp" width="100%" alt="Rounak Gupta, Software Engineer. Visit my portfolio."></a>

<p align="center">
  <a href="https://portfolio-ebon-tau-66.vercel.app/"><strong>Portfolio</strong></a> ·
  <a href="https://www.linkedin.com/in/rounak-gupta-256536259/"><strong>LinkedIn</strong></a> ·
  <a href="mailto:rounakzone6@gmail.com"><strong>Email</strong></a> ·
  <a href="https://wa.me/917667991277"><strong>WhatsApp</strong></a>
</p>

I’m a full-stack engineer in India. I build web apps with **TypeScript, React and Node.js**.<br>
My favorite bugs take two people to reproduce.

<details>
<summary><strong>Who gets the last sari if two people check out at once?</strong></summary>

A cashier scans the last sari just as a shopper orders it online. Both screens show one left. If each checkout trusts that number, the shop can sell the same sari twice.

For [in-store billing](https://github.com/Rounakzone6/anmol_vastralay/blob/1d28bce72f8460f81bf008b74754b0c621f7d18f/anmol-backend/src/routers/pos.router.ts#L449-L468) and [cash on delivery](https://github.com/Rounakzone6/anmol_vastralay/blob/1d28bce72f8460f81bf008b74754b0c621f7d18f/anmol-backend/src/services/order.service.ts#L199-L220), I check and reduce the stock in a single PostgreSQL update.

```ts
const updated = await tx.productVariant.updateMany({
  where: {
    id: item.variantId,
    productId: item.productId,
    stockQty: { gte: item.quantity },
  },
  data: { stockQty: { decrement: item.quantity } },
});
```

The first transaction to commit gets the sari. The other updates zero rows. I use that result to roll back the second order and return a conflict.

</details>

## Selected projects

<table>
  <tr>
    <td width="25%" align="center">
      <a href="https://github.com/Rounakzone6/anmol_vastralay"><img src="./images/anmol-vastralay.webp" width="100%" alt="Anmol Vastralay repository"></a>
    </td>
    <td>
      <p><strong><a href="https://github.com/Rounakzone6/anmol_vastralay">Anmol Vastralay</a></strong></p>
      <p>Online and in-store orders share stock. My <a href="https://github.com/Rounakzone6/anmol_vastralay/blob/1d28bce72f8460f81bf008b74754b0c621f7d18f/anmol-backend/src/services/stock-concurrency.spec.ts#L29-L158">concurrency test</a> starts ten checkouts for the last three saris and expects exactly three sales.</p>
      <code>Next.js</code> <code>NestJS</code> <code>PostgreSQL</code>
    </td>
  </tr>
  <tr>
    <td width="25%" align="center">
      <a href="https://github.com/Rounakzone6/Final-Year-Project"><img src="./images/nestify.webp" width="100%" alt="Nestify repository"></a>
    </td>
    <td>
      <p><strong><a href="https://github.com/Rounakzone6/Final-Year-Project">Nestify</a></strong></p>
      <p>In my final-year project, students can compare hostel rents, filter by meal preference and <a href="https://github.com/Rounakzone6/Final-Year-Project/blob/d4d7cf5f35663d286f191b76f1e90f1c1aec7175/frontend/src/pages/hostel/HostelDetails.jsx#L145-L178">view each hostel on a map</a>.</p>
      <code>React</code> <code>Express</code> <code>Google Maps</code>
    </td>
  </tr>
  <tr>
    <td width="25%" align="center">
      <a href="https://github.com/Rounakzone6/ScholarNest"><img src="./images/scholarnest.webp" width="100%" alt="ScholarNest repository"></a>
    </td>
    <td>
      <p><strong><a href="https://github.com/Rounakzone6/ScholarNest">ScholarNest</a></strong></p>
      <p>Students buy and sell used books on campus. A <a href="https://github.com/Rounakzone6/ScholarNest/blob/6db54fe8da39254ac82e2c97783785812958bdd4/backend/controllers/orderController.js#L10-L32">single MongoDB update</a> keeps two buyers from reserving the same copy.</p>
      <code>Node.js</code> <code>MongoDB</code> <code>Cloudinary</code>
    </td>
  </tr>
</table>

## A little more about me

- **Internship** · I built Salesforce apps with Apex and Lightning Web Components. I used n8n to create invoices in Xero when a deal closed and sync payment updates back to Salesforce.
- **Problem solving** · I’ve solved [**900+ LeetCode problems**](https://leetcode.com/u/rounakgupta750/) in C++.
- **Education** · B.Tech in Computer Science and Engineering · BBDNIIT Lucknow, 2026 · CGPA **8.41/10**

I’m open to **backend and full-stack roles**. [Tell me what your team is building](mailto:rounakzone6@gmail.com).
