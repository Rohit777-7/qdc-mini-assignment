# ANSWERS.md

## 1.

The current implementation stores orders in memory, which is suitable only for development. In a production environment, I would replace the in-memory array with a database such as PostgreSQL or MongoDB. I would also introduce a repository layer to separate business logic from data access logic. This would provide data persistence, better scalability, concurrency handling, and easier maintenance.

## 2.

Returning either an Order object or an error object creates inconsistent API responses. In a real-world API, I would use proper HTTP status codes and NestJS exceptions such as NotFoundException. This provides a consistent contract for clients and simplifies error handling.

## 3.

For a larger dashboard, I would introduce a dedicated API service layer and custom React hooks. Libraries such as React Query would help manage caching, loading states, retries, and synchronization. This keeps components focused on presentation while data-fetching logic remains reusable and maintainable.

## 4.

The current model lacks customer contact details, payment status, delivery information, pricing, garment quantities, special instructions, timestamps for workflow stages, and audit fields. Adding these fields would better represent real-world laundry operations and support business workflows.

## 5.

AI-generated code may contain logic errors, security vulnerabilities, performance issues, and missing edge-case handling. Before deploying, I would perform code reviews, write tests, validate requirements, run static analysis tools, and verify behavior against business rules.

## 6.

I would use WebSockets or Server-Sent Events to provide near real-time updates. When a garment status changes, the backend would push updates to connected clients. This improves responsiveness but introduces additional complexity around connection management and infrastructure.
