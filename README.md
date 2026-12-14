<img src="./assets/profile-header.svg" width="100%" alt="Alekh Chaudhary — Software Engineering × Product Design · Kathmandu, Nepal">

<p align="center">
  <a href="https://chaudharyalekh.vercel.app/"><strong>Portfolio</strong></a> &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/alekh-chaudhary/">LinkedIn</a> &nbsp; / &nbsp;
  <a href="mailto:chaudharyalekh@gmail.com">Email</a> &nbsp; / &nbsp;
  <a href="https://github.com/ialekhc?tab=repositories">Repositories</a>
</p>

## About me

I’m Alekh, a software engineer and UI/UX designer based in Kathmandu, Nepal. I specialise in **Flutter and native Android development** and I’m pursuing a master’s degree in Software Engineering.

I work on products that people use during a shift, from taking a restaurant order to checking a candidate’s travel documents. I start by mapping what each person needs to see and do. Then I prototype the screens in Figma, build reusable components and connect them to the backend.

One detail I pay close attention to is what happens between taps. If a connection drops just after someone submits an order, the interface should make it clear whether the order went through and whether it’s safe to try again.

## Selected projects

### [Digit Restaurant POS](https://github.com/ialekhc/digit-restaurant-pos)

A drink can be ready while the kitchen is still preparing the main course. The POS tracks each item separately, so bar and kitchen staff can work through their own queues while the server manages one table order.

I keep the backend in a single Express application with separate modules for each business area. [Architecture tests](https://github.com/ialekhc/digit-restaurant-pos/blob/main/server/src/architecture.test.js) check that modules use each other’s public entry points and that shared code stays independent of business logic.

`React` `Node.js` `Express` `PostgreSQL`

### [DokoMandu](https://www.dokomandu.com/)

I’m building three Flutter apps around the same order. Customers choose a delivery time and follow progress. Merchants manage availability and preparation. Riders see where to collect the order and where to take it.

A single status change means something different in each app. When a meal is ready, the kitchen has finished its work, the rider needs pickup details and the customer is still waiting for delivery. I design those screens together so the customer can distinguish “ready for pickup” from “on the way”.

`Flutter` `Dart` `Riverpod` `Dio` `go_router`

### Candidate Tracker

I built a recruitment dashboard that brings interview notes, documents and visa progress into one candidate record. Recruiters can see which checks are complete and what still needs attention before deployment.

For example, a candidate can have a visa and a flight booked while reimbursement is still pending. The tracker treats reimbursement as a separate requirement, so the team can see what’s holding up deployment without searching through interview notes.

`Next.js` `TypeScript`

## Engineering toolkit

| Area | Tools |
|---|---|
| Mobile | Flutter, Dart, Kotlin, Jetpack Compose |
| Interface design | Figma, Material 3, Rive |
| Web and APIs | TypeScript, React, Next.js, Node.js, NestJS, Express |
| Data and deployment | PostgreSQL, MongoDB, Redis, Firebase, Docker, Nginx |

## More to explore

- [Flutter and Rive](https://github.com/ialekhc/rive-animations) — Experiments with interactive animation in Flutter.
- [Digit Nepal](https://github.com/ialekhc/DigitNepal-Web) — A company website built with Next.js, Tailwind CSS and Framer Motion.

**Currently exploring** how to translate Figma component variants into reusable Jetpack Compose components.
