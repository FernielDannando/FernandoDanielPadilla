# Offline-first Operations & Billing Preparation

**Project type:** private small-business application  
**Status:** implemented core workflows; family/business pilot and reconciliation against the accounting system are pending.

## Problem

A paper-based delivery workflow creates repeated data entry and makes it difficult to reconcile delivery records with sales reports and billing. The solution must work even when staff cannot rely on internet access.

## Solution

The application separates delivery capture, owner reporting and accounting preparation into role-specific interfaces.

- Delivery capture with structured fields and validations.
- Offline persistence with IndexedDB.
- QR-based transfer of delivery records between authorized installations.
- Sales reporting and billing summaries consolidated by customer, product and period, while retaining the original delivery-level breakdown.
- Export and history for manual reconciliation with the accounting system.

The application prepares billing data; it does not issue or stamp tax invoices.

## Engineering

Angular, TypeScript, browser storage and automated tests. Emphasis on local data integrity, role separation and traceability. The first operational pilot is intended to verify the workflow before further expansion.

## Repository

Source code and business records are private. This page is a non-confidential portfolio summary; no client data or deployment details are included.
