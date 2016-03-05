# BOUN Food Coop Requirement Document

## Product Requirements
1. Products should have following fields(attributes):
   1. Weight, Size or Quantity
   2. Price
   3. Category
   4. Producer
   5. Description
   6. Images
2. Products should be registered by the producers.
   1. Producer should fill the product fields (attributes) for the registration
   2. Producer should not be able to register a product without price and size information.
   3. The system should persist the product information after producer fill at least the required fields and click "Save" button.

***

## Member Requirements
1. Members should sign up to the system
   1. Name, surname, address, e-mail and password information is required.
   2. The system should save the password hash for security purposes.
2. Registered members should be able to log in to the system.
   1. Members should give e-mail and password information to log in to the system.
   2. If e-mail or password fields are empty, user should be warned about the situation.
3. Members should be able to rate the products.
4. Members should be able to comment to the products.
5. Members should be able to see the product and producer pages.
6. Members should have profile pages presents themselves.
   1. A Member profile has members-only or private visibility options.
7. Members should see the works announced by Food Co-Op administrators.
8. Member customers should be able to get discount from the system.
9. Members should become active after they pay the fee.
10. Members can become a volunteer worker
   1. Members can become a volunteer worker for selling process
   2. Members can become a volunteer worker for stock management process
   3. Seller volunteer members should be able to use calculation module in their volunteer work time period.
   4. Volunteers should be able to register using a scheduler.
11. Administrator is also a member, however admin members should be able to allow specified areas in the system.
12. Members should be able to see the statistical information about the system.
13. Members should be able to create and view an event.
14. Only members who have already bought a product should be able to rate it.


***

## System Requirements
1. Home page should include the announcements and news from the Food Co-Op.
2. There should be "About Us" page containing address and telephone information.
3. System should report the sale and stock statistics.
4. System should have work announcements for members.

***

## Producer Requirements
1. Producers should have profile pages.
   1. Producer page should include the products of the producer.
   2. Producer page should include the address of the producer.
   3. Producer page should include the comments from the members.
2. Producers can be individual or group.
3. Producer registrations should be done by web site administrator.