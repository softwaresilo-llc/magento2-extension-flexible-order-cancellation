# Magento 2 Extension Flexible Order Cancellation

This Magento 2 Extension adds controlled cancellation workflows for Magento orders. It is built for merchants who need clearer cancellation actions, configurable status restrictions, mass cancellation, and optional customer notifications.

Flexible Order Cancellation helps teams cancel eligible orders without relying on inconsistent manual handling. Admin settings define when cancellation is allowed and what communication should happen afterward.

## What it is used for

- Add a dedicated cancellation action to Magento order views
- Cancel eligible orders from the admin order grid
- Restrict cancellation by configured order statuses
- Keep Magento lifecycle rules intact
- Add cancellation comments to the order history
- Send optional customer email notifications
- Keep cancellation behavior consistent for support and operations teams

## Typical Magento 2 use cases

- Support teams cancelling pending or processing orders
- Operations teams handling failed fulfillment cases
- Bulk cancellation of selected orders
- Controlled cancellation when only certain statuses are allowed
- Customer notification after an order is cancelled
- Cleaner audit trail for cancellation actions

## Feature overview

Flexible Order Cancellation adds cancellation controls to Magento admin. The extension checks configured status rules before allowing a cancellation action, then writes the cancellation result back into the normal Magento order history.

This keeps cancellation predictable: teams can cancel eligible orders faster, while restricted statuses stay protected.

## Screenshots

### Order view cancellation button

![Magento 2 Flexible Order Cancellation order view button](screenshots/order-cancellation-order-view-button.png)

Admins can cancel eligible orders directly from the order view.

### Order grid mass action

![Magento 2 Flexible Order Cancellation mass action](screenshots/order-cancellation-mass-action.png)

Mass actions help process several eligible order cancellations at once.

### General settings

![Magento 2 Flexible Order Cancellation general settings](screenshots/order-cancellation-general-settings.png)

Configuration controls when cancellation actions are available.

### Email notification settings

![Magento 2 Flexible Order Cancellation email settings](screenshots/order-cancellation-email-settings.png)

Optional notification settings define whether customers are informed after cancellation.

### Cancelled order detail

![Magento 2 Flexible Order Cancellation cancelled order detail](screenshots/order-cancellation-admin-detail.png)

Cancelled order details remain visible in Magento admin for follow-up and audit.

### Customer order status

![Magento 2 Flexible Order Cancellation customer order status](screenshots/order-cancellation-customer-status.png)

Customers can see the cancelled order state in the account area when applicable.

## Installation

This is a commercial Magento 2 Extension. The source code is not published in this repository.

Customers receive access through SoftwareSilo after purchase. Installation and update instructions are available in the customer account and in the documentation.

## Documentation

- Product page: https://softwaresilo.io/en/magento2-extension-flexible-order-cancellation
- Documentation: https://kb.softwaresilo.io/order-cancellation
- Support: https://softwaresilo.io/en/contact

## License

Commercial license. This repository is an information page only and does not grant usage rights for the extension.
