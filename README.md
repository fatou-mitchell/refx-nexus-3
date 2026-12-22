<h1 align="center">Refx Nexus 3 - Multi-Protocol Industrial Traffic Routing on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-7c3aed?style=flat&labelColor=24292e" alt="Version v1.0"></p>

<p align="center"><i>Refx Nexus 3, industrial device routing, failover, diagnostics, Windows 10/11</i></p>

<p align="center"><img src="./assets/cover.png" alt="Refx Nexus 3 on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">📀 PowerShell Setup Button</h2>
​
<p align="center">
  <a href="https://fatou-mitchell.github.io/refx-nexus-3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A controls engineer running a five-line packaging cell. Has used Refx Nexus 3 for three years to route PLC, Modbus, and OPC UA traffic between machines and the plant historian, and to keep the cell talking when a link drops.
​
## Opening question

> Q: What does a normal day with Refx Nexus 3 actually look like for you?

Most mornings I open the route map and check that all four protocol bridges are green before the first shift starts. If a serial gateway is flapping, the diagnostics view tells me which endpoint dropped and when, so I can fix it before the line is waiting on me.

## On the workflow

> Q: How do you start a new project in Refx Nexus 3?

I duplicate the last working project file and strip the routes I do not need. That keeps the failover rules and polling intervals I already trust. Then I add devices in the device table and let the route wizard wire them up. Faster than starting blank every time.

> Q: What does the middle of a session look like?
​
Lots of time in the live traffic monitor. When a tag stops updating I filter by device and watch the raw frames. Half the time it is a timeout setting, not a broken cable. The failover log is the other place I live, checking that the backup path actually took over.

> Q: How do you finish and hand off a project?

I export the route configuration as a readable report and drop it in the machine folder. The maintenance techs get the same diagnostics view I use, so they can see a dead link without calling me. I also archive the project file with the date in the name.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Failover | worth testing before go-live |
| Polling intervals | best kept at defaults |
| Diagnostics | the reason to buy it |
| Serial bridges | overrated in 2024 |
| Route naming | worth learning early |

## Closing question

> Q: What would you tell someone starting with Refx Nexus 3 today?

Set your route names to match the physical panel labels on day one. It sounds trivial, but when something drops at 2 a.m. you want the alarm to say "Line 3 filler" and not "Route 14." Everything downstream gets easier after that.

## Notes

Refx Nexus 3 is a product of its respective vendor. All trademarks belong to their owners. This page is an independent write-up and is not affiliated with or endorsed by the vendor.

<!-- m:3b31feb6b0 -->

