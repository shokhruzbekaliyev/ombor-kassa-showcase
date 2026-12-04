# Ombor + Kassa: inventory and point-of-sale system

A system for a computer shop: stock control, a cash register for sales, receipt printing and a manager panel. Interface languages: Uzbek (Latin and Cyrillic), Russian and English.

The source code is private. This repository describes what the product does and how it is built.

## What it does

Cashiers sell, take cash with automatic change calculation and print receipts. Shifts open with a starting cash amount and close with a blind cash count, so the expected total is shown only after the cashier counts. Managers see all shifts and differences, stock, prices, reports and staff. Barcode scanners work like a keyboard.

## Built for trust

Stock changes only through receipts of goods, sales and manager corrections with a reason, and every change goes to a movement journal that the database itself does not allow to edit or delete. Receipts are never deleted, only cancelled by a manager with a reason. An audit page checks the numbers automatically, and the app makes daily backups.

## Stack

Python, Flask, SQLite. Runs on a shop computer in the local network or on a server.

## Author

Shohruzbek Aliyev, founder of Altron IT Team MChJ. More projects: https://altron.uz
