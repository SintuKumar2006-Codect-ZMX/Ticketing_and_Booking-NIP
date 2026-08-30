# NIP-MovieTicket-SintuKumar

## 📌 Overview

This project is a **Movie Ticket Booking Management application** built on Pega as part of the NIP program.

It demonstrates how to design and manage structured workflows for cinema operations, including show setup, capacity and pricing configuration, and automated cost calculation.

## 🚀 Features

* **Show Intake** – Collects movie, show date, and show time.
* **Schedule Setup** – Configures booking eligibility date and maximum booking limit.
* **Capacity Pricing** – Captures seat capacity, ticket price, and show type, and calculates show setup cost.
* **Show Activation** – Routes the show to the correct work queue and tracks SLA status.
* **Resolution** – Finalizes the setup with approval, notification recipient, and case closure.

## 🗂️ Case Lifecycle Stages

The case lifecycle is organized into the following stages:

1. Show Intake
2. Schedule Setup
3. Capacity Pricing
4. Show Activation
5. Resolution

## 📊 Data Objects

### Movie

**Data Object Name:** `Movie`

**Properties:**

* Movie Name
* Genre
* Show Date
* Show Time
* Seat Capacity

### Show

**Data Object Name:** `Show`

**Properties:**

* Show Name
* Assigned Screen
* Show Type
* Linked Movie

## 🧮 Business Rule

**Rule Name:** `CalculateShowSetupCost`

**Rule Type:** `Declare Expression`

**Properties Used:**

* `SeatCapacity`
* `TicketPrice`

The rule automatically calculates the **Show Setup Cost** based on the configured seat capacity and ticket price.
