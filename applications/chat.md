---
title: Chat
description: 
published: true
date: 2026-12-22T06:55:31.345Z
tags: 
editor: markdown
dateCreated: 2023-03-09T04:44:07.894Z
---

<div style="display:flex;align-items:center;gap:0.5rem;flex-wrap:wrap;margin-bottom:1rem"> <a href="https://mods.saito.io/chat.saito" class="is-asset-link" style="display:inline-flex;align-items:center;gap:0.35rem;padding:0.55rem 0.9rem;border:1px solid #ccc;border-radius:6px;background:#fff;color:#333 !important;text-decoration:none;line-height:1;white-space:nowrap;"> <span>⬇</span> <span>Download Module</span> </a> <a href="https://github.com/SaitoTech/saito/tree/master/node/mods/chat" style="display:inline-flex;align-items:center;gap:0.35rem;padding:0.55rem 0.9rem;border:1px solid #ccc;border-radius:6px;background:#fff;color:#333 !important;text-decoration:none;line-height:1;white-space:nowrap;"> <span>Source Code</span> <span style="font-size:0.85em;">↗</span> </a> <a href="https://wiki.saito.io/applications/install" style="display:inline-flex;align-items:center;gap:0.35rem;padding:0.55rem 0.9rem;border:1px solid #ccc;border-radius:6px;background:#fff;color:#333 !important;text-decoration:none;line-height:1;white-space:nowrap;"> <span>Installation Guide</span> <span style="font-size:0.85em;">↗</span> </a> </div> 


# Saito Chat

[Saito Chat](https://saito.io/chat/) lets you send chat messages, images and files directly to your friends over the Saito network. On adding a contact to your chat list, your browser will perform a cryptographic handshake to enable end-to-end encryption.

- Saito Chat [source code.](https://github.com/SaitoTech/saito-lite-rust/tree/master/mods/chat)

![chat-aug-2024.png](/chat-aug-2024.png)

Saito Chat is both an on-chain and off-chain application, while your browser will receive the majority of chat messages directly from other peers, it is also possible to fall back to fully on-chain communications. The application supports both public/group chats and private encrypted chats.

The chat module is easy to integrate with other applications and provides plug-and-play tools for adding chat functionality in other apps. You can see it in the sidebar of [Red Square](/applications/redsquare) as well as within the [Saito Arcade](/applications/arcade). The module is also used to handle customer-to-seller messaging with the [Saito Store](/applications/store).

## How to Add a Contact

To add a friend to Saito Chat click on the "..." menu at the top-right of your Chat menu and select the appropriate option based on the type of account you are trying to add. You can also add contacts by clicking on their username or publickey. This will pull up the User Menu shown in the image below.

![chat-private.png](/chat-private.png)

It normally takes a minute or two for the network to perform a key exchange needed to securely and efficiently communicate off-chain with your new contact. Their address will not be added to your Chat menu until this process is complete. If the person you are adding is not online, you will need to wait until they connect until their wallet can provide the information needed to connect you. Their wallet will receive your request as soon as they re-join the network.

