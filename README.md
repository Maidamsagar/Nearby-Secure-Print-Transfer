# QuickPrint Local - Secure Offline PDF Printing System

## 1. Project Idea

QuickPrint Local is a secure offline-friendly PDF printing system designed for local print shops, Xerox shops, colleges, and document centers.

The main goal is to allow users to send PDF files from their mobile/laptop to a nearby print shop desktop app without using WhatsApp, email, USB drives, or permanent file sharing.

The file is transferred only for printing, protected using a PIN, and automatically deleted after printing.

---

## 2. Problem Statement

In many print shops, customers usually share files through:

- WhatsApp
- Email
- USB drives
- Google Drive links
- Bluetooth/manual transfer

This creates problems such as:

- Privacy risk
- Files staying in shopkeeper's phone/computer
- Slow file searching
- Internet dependency
- USB virus risk
- Confusion when many customers send files at the same time

QuickPrint Local solves this by creating a secure temporary print handoff system.

---

## 3. Core Concept

The user selects a PDF from mobile or laptop.

The file is transferred to the shop desktop app through a local connection.

The desktop app receives the file in a locked/temporary state.

The shopkeeper can print the file only after entering a 6-digit PIN shown on the user’s app.

After printing, the file is automatically deleted.

Flow:

```text
User selects PDF
↓
PDF is encrypted/temporarily locked
↓
File is sent to shop desktop app
↓
Shopkeeper enters 6-digit PIN
↓
File unlocks only for printing
↓
File is printed
↓
File auto-deletes