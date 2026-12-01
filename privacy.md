# StarDrop — Privacy Policy

**Effective Date:** December 1, 2026  
**Application Name:** StarDrop  
**Developer:** im.saleo (`SXD`)  

## 1. Overview
This Privacy Policy explains what information **StarDrop** ("the Bot") collects, how that information is used, how long it is retained, and how users or server administrators can request its deletion. By inviting **StarDrop** to a Discord server or interacting with its commands and buttons, you agree to the practices described below.

## 2. Information We Collect
**StarDrop** operates exclusively using Discord's standard `Guilds` gateway intent and slash command interactions. It collects only the minimum identifiers required to run giveaways:

* **Server & Channel Identifiers:** Discord Server (Guild) IDs, Channel IDs, and Giveaway Message IDs used to post, update, conclude, and log giveaways.
* **User Identifiers & Participation Records:** Discord User IDs and entry timestamps recorded when a member enters a giveaway, wins a giveaway, hosts a giveaway, or claims a winner-only reward.
* **Server Configuration & Templates:** Per-server settings configured by administrators, including spinning wheel preferences (`/gspin`), winner DM alert toggles (`/gdm`), audit log channel bindings (`/glog`), saved giveaway presets (`/gpreset`), and queued scheduled giveaways (`/gschedule`).
* **Giveaway Content:** Prize titles, winner counts, required role IDs, entry milestone targets, and optional hidden reward text (`secret_prize`) supplied by server hosts.

## 3. Information We Do Not Collect
* **StarDrop** does **not** use privileged intents (`MESSAGE_CONTENT` or `GUILD_MEMBERS`) and does **not** read, monitor, or store general chat messages in any server.
* **StarDrop** does **not** collect email addresses, IP addresses, payment details, or Discord account credentials or tokens.

## 4. How We Use Information
Collected data is used strictly to provide and maintain **StarDrop's** core functionality:
* Managing active giveaway timers, entry lists, and randomized winner selection.
* Delivering private winner-only rewards via the **Claim Reward** button and optional winner Direct Message notifications.
* Recording giveaway audit logs in the designated server log channel when enabled by a server administrator.
* Diagnosing technical issues and preventing abuse or spam.

## 5. Data Sharing & Third Parties
* **No Data Selling or Advertising:** We never sell, rent, trade, or disclose Discord API data to data brokers, advertising networks, or third-party marketers.
* **No AI or Machine Learning Training:** Data processed through **StarDrop** is never used to train machine learning or artificial intelligence models.
* **Infrastructure Hosting:** Bot data is stored on our private cloud hosting environment solely to operate the service and maintain persistence across bot restarts.

## 6. Data Retention & Deletion Requests
* **Retention:** Active giveaway records, presets, schedules, and server settings remain stored until removed by a server administrator (for example, deleting presets or schedules, or disabling `/glog`) or until a deletion request is processed.
* **Your Rights & Data Deletion:** Any user or server owner may request the deletion of their stored User ID, Server ID, or associated giveaway records at any time by contacting **im.saleo** through the official **StarDrop Support Server** (`https://discord.gg/T6wnbPaZQa`). Verified deletion requests are completed within **7 days**.

## 7. Children's Privacy
**StarDrop** is intended only for individuals who meet Discord's minimum age requirement (at least 13 years old, or the minimum age required by law in your jurisdiction). We do not knowingly collect data from underage users.

## 8. Changes to This Policy
We may update this Privacy Policy as new features are added to **StarDrop**. Any revisions will be posted at this same URL with an updated effective date.
