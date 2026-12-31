# AI Support Agent for Zendesk

An AI agent that answers routine customer questions and passes the rest to a person.

Built by **Alexandr Iarovoi**.

![Demo page: a chat with the fictional tea shop Kettle & Fern](images/demo-page.png)

*Preview of the demo page. Kettle & Fern is a fictional shop. The orders, customers and answers in this picture are examples, not real data.*

## What it does

- **Answers routine questions** from a knowledge base that you approve
- **Passes difficult requests to a person**, for example refunds, complaints and unclear questions
- **Writes an internal note** for your team: what the customer wants and why the agent passed it on
- **Adds tags to the ticket**, so your team can find these requests quickly
- **Stops replying after the handoff**, so the agent and your team do not answer at the same time

## How it works

```mermaid
flowchart TD
    A[Customer writes a message] --> B[Agent reads the message<br/>and the knowledge base]
    B --> C{Can the agent<br/>answer safely?}
    C -- Yes --> D[Reply is checked]
    D -- Passed --> E[Customer gets the answer]
    D -- Not passed --> F[Handoff to a person]
    C -- No --> F
    F --> G[Ticket gets tags and<br/>an internal note]
    G --> H[Your team replies]
```

## Example conversation

This is an invented example with the fictional shop.

> **Customer:** Where is my order 1001? My email is anna@example.com
>
> **AI agent:** Your order 1001 shipped yesterday with Royal Mail and is in transit. The first scan can take a day to appear.
>
> **Customer:** My mug arrived broken, I want a refund
>
> **AI agent:** I'm sorry your mug arrived broken. I'm passing this to a specialist. Please keep a photo of the mug and its packaging ready, along with your order number.

What the support team sees:

> **Summary:** Customer received a broken mug and wants a refund. Order number not given yet.
>
> **Reason:** refunds are made by a person

## What can be set up for you

- The knowledge base, made from your FAQ and policies
- The topics the agent can answer, and the topics it must always pass to a person
- The tone of the replies
- The languages for replies
- The tags and notes your team sees

## Safety

- The agent is told to use only approved information and to pass a question on when it is not sure
- Refunds and other money decisions are made by a person
- Replies are checked automatically before they are sent
- The agent can be stopped quickly if something goes wrong
- Access keys and customer data are never stored in this repository

No AI agent is perfect. That is why we test it on your real questions first, and why a person can always take over.

## Current status

- The agent works in my own **Zendesk** test account
- It has **not been used by paying clients yet**. I am looking for my first ones
- The public demo chat is **not open yet**
- Other help desks need separate work, which we agree on before starting

A good first step is a small version: one channel and your most common questions.

## About this repository

This page describes the project. The source code is private, so it is not published here.

## Contact

Please message me on the freelance platform where you found this link.
