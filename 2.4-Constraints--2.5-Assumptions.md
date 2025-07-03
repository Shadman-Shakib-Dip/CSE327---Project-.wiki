# 2.4 Constraints

This section identifies the limitations that may affect the software's development, deployment, or operation. These constraints must be considered throughout the project lifecycle.

### 2.4.1 Technical Constraints

* The system must be developed using Python for backend development with the Django REST Framework.

* JavaScript and React for the frontend user interface.

* PostgreSQL will be used as the primary database.

* Only standard RESTful API architecture will be followed for system integration.

* The system will support English as the default language. Additional language support may be considered later.

* Use of only open-source or licensed software components is allowed.

### # 2.4.2 Third-Party Dependencies

The system depends on external service providers, including:

* Payment gateways: bKash, Stripe, or similar

* Delivery and shipment tracking services

* Email notification services (e.g., SMTP, SendGrid)

* Authentication services (e.g., Google, Facebook login)

* Changes in terms of service, downtime, or performance issues from these providers may disrupt related system features.

### # 2.4.3 Device and Browser Compatibility
 The system must function on:

> Desktop computers (Windows, macOS)

> Tablets (Android, iOS)

> Smartphones (Android, iOS)

> Supported browsers include:

> Latest versions of Google Chrome, Mozilla Firefox, Microsoft Edge, and Safari

> The system is not optimized for:

> Older browsers such as Internet Explorer

> Devices with very low screen resolutions

### 2.4.4 Legal and Regulatory Constraints

The system must comply with applicable legal requirements, including:

 * GDPR for data protection and user privacy (for international users)

* Bangladesh ICT Law and E-commerce Regulations

* Terms and conditions of third-party service providers

* Non-compliance with these regulations may result in legal action or service restrictions.

* ### 2.4.5 Hosting and Infrastructure Constraints
 The system will initially be hosted on a shared cloud infrastructure, which may impose limitations on:

* Server performance under high traffic

* Data storage capacity

* Scalability

* Future upgrades to dedicated or scalable cloud servers are planned based on user growth.

### 2.4.6 Performance and Resource Constraints
* The system should support up to 1,000 concurrent users during the initial deployment.

* Heavy operations like real-time analytics may be limited or queued to manage server load.

* Application response time should be under 2 seconds for standard operations under normal conditions.

# 2.5 Assumptions 

The following assumptions have been made regarding the system's development, deployment, and operation. If any of these assumptions prove incorrect, project costs, timelines, or functionality may be affected.

### 2.5.1 Internet Availability
* All users and administrators are assumed to have access to reliable, high-speed internet.

* The system's key functions depend on internet connectivity, such as authentication, checkout, notifications, and order tracking.

### 2.5.2 User Devices and Software
Users will access the system using:

* Updated devices (computers, smartphones, tablets)

* Modern browsers, updated to their latest stable versions

* The system is not designed for outdated or unsupported devices and browsers.

### 2.5.3 Administrative Operations
It is assumed that system administrators will:

* Regularly monitor system performance and logs.

* Update product information, pricing, and stock levels.

* Manage user accounts and respond to support requests.

* Neglecting these responsibilities may lead to incorrect information being displayed or delayed customer service.

### 2.5.4 Third-Party Service Stability
* Third-party service providers (e.g., payment gateways, delivery services) will remain operational and accessible.

* These providers' long-term disruption or policy changes may require technical modifications or alternative service integration.

### 2.5.5 User Technical Knowledge
It is assumed that:

* End-users possess basic knowledge of using web and mobile applications.

* Administrative users are familiar with managing web dashboards and using standard computer functions.

* No advanced technical expertise is expected from general users.

### 2.5.6 Stakeholder Participation
It is assumed that project stakeholders (developers, product owners, clients) will:

* Provide timely feedback during development.

* Approve project milestones without significant delays.

* Participate in testing and quality assurance processes.